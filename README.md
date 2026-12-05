
name: Windows Cloud RDP

on:
  workflow_dispatch:

permissions:
  contents: read

jobs:
  build:
    runs-on: windows-latest
    timeout-minutes: 350

    steps:
      # ------------------------------------------
      # 1. Prepare and validate secrets
      # ------------------------------------------
      - name: 1. Validate configuration
        shell: pwsh
        env:
          RDP_PASSWORD: ${{ secrets.RDP_PASSWORD }}
          TAILSCALE_AUTHKEY: ${{ secrets.TAILSCALE_AUTHKEY }}
        run: |
          if ([string]::IsNullOrWhiteSpace($env:RDP_PASSWORD)) {
            throw "RDP_PASSWORD secret is missing"
          }

          if ([string]::IsNullOrWhiteSpace($env:TAILSCALE_AUTHKEY)) {
            throw "TAILSCALE_AUTHKEY secret is missing"
          }

          Write-Host "Configuration validated."

      # ------------------------------------------
      # 2. Create administrator account
      # ------------------------------------------
      - name: 2. Create Admin Account
        shell: pwsh
        env:
          RDP_PASSWORD: ${{ secrets.RDP_PASSWORD }}
        run: |
          $Username = "RdpAdmin"

          $SecurePassword = ConvertTo-SecureString `
            $env:RDP_PASSWORD -AsPlainText -Force

          $ExistingUser = Get-LocalUser `
            -Name $Username -ErrorAction SilentlyContinue

          if ($ExistingUser) {
            Set-LocalUser -Name $Username -Password $SecurePassword
          }
          else {
            New-LocalUser `
              -Name $Username `
              -Password $SecurePassword `
              -Description "Remote Desktop Administrator" `
              -PasswordNeverExpires
          }

          Enable-LocalUser -Name $Username

          Add-LocalGroupMember `
            -Group "Administrators" `
            -Member $Username `
            -ErrorAction SilentlyContinue

          Write-Host "Administrator account configured."

      # ------------------------------------------
      # 3. Enable Remote Desktop
      # ------------------------------------------
      - name: 3. Enable Remote Desktop
        shell: pwsh
        run: |
          $RdpPath = "HKLM:\System\CurrentControlSet\Control\Terminal Server"

          Set-ItemProperty `
            -Path $RdpPath `
            -Name "fDenyTSConnections" `
            -Value 0

          # Keep Network Level Authentication enabled
          $TcpPath = "$RdpPath\WinStations\RDP-Tcp"

          Set-ItemProperty `
            -Path $TcpPath `
            -Name "UserAuthentication" `
            -Value 1

          # Disable broad built-in RDP rules
          Get-NetFirewallRule `
            -DisplayGroup "Remote Desktop" `
            -ErrorAction SilentlyContinue |
            Disable-NetFirewallRule

          # Allow RDP only from Tailscale IPv4 range
          New-NetFirewallRule `
            -DisplayName "Tailscale Secure RDP" `
            -Direction Inbound `
            -Protocol TCP `
            -LocalPort 3389 `
            -RemoteAddress "100.64.0.0/10" `
            -Action Allow `
            -Profile Any

          # Start Remote Desktop service
          Set-Service -Name TermService -StartupType Automatic

          Start-Service -Name TermService

          Write-Host "Remote Desktop configuration completed."

      # ------------------------------------------
      # 4. Install Tailscale
      # ------------------------------------------
      - name: 4. Install Tailscale
        shell: pwsh
        run: |
          $Installer = "$env:TEMP\tailscale-setup.msi"

          Invoke-WebRequest `
            -Uri "https://pkgs.tailscale.com/stable/tailscale-setup-latest-amd64.msi" `
            -OutFile $Installer

          Start-Process msiexec.exe `
            -ArgumentList "/i `"$Installer`" /quiet /norestart" `
            -Wait

          $Tailscale = "$env:ProgramFiles\Tailscale\tailscale.exe"

          if (!(Test-Path $Tailscale)) {
            throw "Tailscale installation failed."
          }

          Write-Host "Tailscale installed."

      # ------------------------------------------
      # 5. Connect to Tailscale
      # ------------------------------------------
      - name: 5. Connect Tailscale
        shell: pwsh
        env:
          TAILSCALE_AUTHKEY: ${{ secrets.TAILSCALE_AUTHKEY }}
        run: |
          $Tailscale = "$env:ProgramFiles\Tailscale\tailscale.exe"

          Start-Sleep -Seconds 5

          & $Tailscale up `
            --authkey="$env:TAILSCALE_AUTHKEY" `
            --hostname="github-rdp-server" `
            --accept-dns=false

          if ($LASTEXITCODE -ne 0) {
            throw "Tailscale connection failed."
          }

          Start-Sleep -Seconds 10

          $IPs = & $Tailscale ip -4

          if ($LASTEXITCODE -ne 0 -or !$IPs) {
            throw "Could not obtain Tailscale IP."
          }

          $TsIP = $IPs | Select-Object -First 1

          Write-Host "================================"
          Write-Host "Tailscale connected successfully"
          Write-Host "Server IP: $TsIP"
          Write-Host "Username: RdpAdmin"
          Write-Host "RDP Port: 3389"
          Write-Host "================================"

      # ------------------------------------------
      # 6. Verify RDP listener
      # ------------------------------------------
      - name: 6. Verify RDP Service
        shell: pwsh
        run: |
          $Ready = $false

          for ($i = 1; $i -le 30; $i++) {

            $Service = Get-Service TermService

            $Listener = Get-NetTCPConnection `
              -LocalPort 3389 `
              -State Listen `
              -ErrorAction SilentlyContinue

            if ($Service.Status -eq "Running" -and $Listener) {
              $Ready = $true
              break
            }

            Start-Sleep -Seconds 2
          }

          if (!$Ready) {
            Get-Service TermService | Format-List *
            Get-NetTCPConnection -ErrorAction SilentlyContinue |
              Where-Object LocalPort -eq 3389

            throw "RDP listener is not ready."
          }

          Write-Host "RDP is listening on port 3389."

          $Listener | Format-Table LocalAddress,LocalPort,State

      # ------------------------------------------
      # 7. Final server information
      # ------------------------------------------
      - name: 7. Server Ready
        shell: pwsh
        run: |
          $Tailscale = "$env:ProgramFiles\Tailscale\tailscale.exe"
          $TsIP = & $Tailscale ip -4 |
            Select-Object -First 1

          Write-Host ""
          Write-Host "======================================"
          Write-Host "       WINDOWS RDP SERVER READY"
          Write-Host "======================================"
          Write-Host "IP Address : $TsIP"
          Write-Host "Username   : RdpAdmin"
          Write-Host "Port       : 3389"
          Write-Host "======================================"
          Write-Host "Open Remote Desktop Connection (mstsc)"
          Write-Host "======================================"

      # ------------------------------------------
      # 8. Keep server alive
      # ------------------------------------------
      - name: 8. Keep Server Alive
        shell: pwsh
        run: |
          for ($i = 1; $i -le 340; $i++) {

            Write-Host "[$i/340] Server running..."

            Start-Sleep -Seconds 60
          }
