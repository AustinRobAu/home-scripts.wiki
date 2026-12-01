Welcome to the home-scripts wiki!


@echo off
set "MSI_URL=https://github.com/rustdesk/rustdesk/releases/download/1.5.3/rustdesk-1.5.3-x86_64.msi"
set "SERVER_HOST=YOUR_SERVER_IP_OR_DOMAIN"
set "PUBLIC_KEY=YOUR_PUBLIC_KEY"
set "TEMP_MSI=%TEMP%\rustdesk-1.5.3-x86_64.msi"

:: 1. Download the MSI using built-in Windows curl
curl -L -o "%TEMP_MSI%" "%MSI_URL%"

:: 2. Install (Change /qn to /qb! if you want a progress bar)
msiexec /i "%TEMP_MSI%" /qn

:: 3. Configure server host and public key
"C:\Program Files\RustDesk\rustdesk.exe" --config "host=%209.38.25.227%,key=%A4BsuMBz6T6VE9ozbfrm8GaZhCFEzw2cdt+UTORuGQU=%"

:: 4. Restart service and clean up
net stop RustDesk && net start RustDesk
del /f /q "%TEMP_MSI%"