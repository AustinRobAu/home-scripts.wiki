Welcome to the home-scripts wiki!

# --- CONFIGURATION ---
$MsiUrl     = "https://github.com/rustdesk/rustdesk/releases/download/1.5.3/rustdesk-1.5.3-x86_64.msi"
$ServerHost = "YOUR_SERVER_IP_OR_DOMAIN"
$PublicKey  = "YOUR_PUBLIC_KEY"
$TempMsi    = "$env:TEMP\rustdesk-1.5.3-x86_64.msi"

# 1. Download the MSI
[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12
Write-Host "Downloading RustDesk 1.5.3 MSI..."
Invoke-WebRequest -Uri $MsiUrl -OutFile $TempMsi

# 2. Install the MSI (Use /qn for completely silent, or /qb! to show a progress bar)
Write-Host "Installing RustDesk..."
Start-Process msiexec.exe -Wait -ArgumentList "/i `"$TempMsi`" /qn"

# 3. Apply hbbs/hbbr host and public key
& "C:\Program Files\RustDesk\rustdesk.exe" --config "host=$209.38.25.227,key=$A4BsuMBz6T6VE9ozbfrm8GaZhCFEzw2cdt+UTORuGQU="
& $RustDeskExe --password "$bob"

# 4. Restart service and clean up
Restart-Service -Name "RustDesk" -Force
Remove-Item -Path $TempMsi -Force
Write-Host "RustDesk 1.5.3 installation and configuration complete."