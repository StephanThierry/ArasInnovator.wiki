## PowerShell script to download Innovator:  
Start in admin mode and paste in the script below  
```
mkdir c:\Install  
cd c:\Install  
Invoke-WebRequest -Uri "https://www.aras.com/-/media/files/innovator/innovator-builds/innovatorsetup.ashx?la=en" -OutFile Innovator.zip
Add-Type -AssemblyName System.IO.Compression.FileSystem
[System.IO.Compression.ZipFile]::ExtractToDirectory("c:\Install\Innovator.zip", "c:\Install")
``` 


## CMD script to fulfill Server pre-req:  
Start in admin mode and paste in the script below  
``` 
@powershell "Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://chocolatey.org/install.ps1'))"
SET "PATH=%PATH%;%ALLUSERSPROFILE%\chocolatey\bin"
cinst netfx-4.5.2-devpack  -y
cinst IIS-WebServer --source windowsfeatures -y
cinst IIS-ASPNET45 --source windowsfeatures -y
cinst IIS-NetFxExtensibility -Source WindowsFeatures  -y
cinst IIS-NetFxExtensibility45 -Source WindowsFeatures  -y
cinst dotnetcore-windowshosting --version 2.1.8  -y
cinst notepadplusplus -y
```   

If you are getting an OAuth 500 error, run these commands:  
```
choco install dotnetfx -y 
choco install aspnetcore-runtimepackagestore --version 2.1.8 -y 
choco install dotnetcore-runtime.install --version 2.1.8 -y 
choco install dotnetcore-windowshosting --version 2.2.5 -y 
```

## SQL Server Express  
https://www.microsoft.com/en-us/sql-server/sql-server-editions-express  
  
## SQL Server Management Studio  
https://docs.microsoft.com/en-us/sql/ssms/download-sql-server-management-studio-ssms?view=sql-server-2017  

The SQL Server Express + Management Studio installation is not always successful using 'choco' - but if you want to give it a try, here are the commands:
```
cinst sql-server-express -y
cinst sql-server-management-studio -y
```
