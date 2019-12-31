# olescan

Installation:
Requires a Windows OS and installation of the oletools utility. Please see https://github.com/decalage2/oletools/wiki/Install. Tested on Windows 10 and Windows Server 2016 using olevba 0.54.2/0.55.dev3 on Python 3.7.4

### [Dockerfile](https://github.com/Rices/olescan/raw/master/oletriage/Docker/Dockerfile):

***
`FROM mcr.microsoft.com/windows/servercore:ltsc2016`

`RUN powershell [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; \`<br/>
 `Invoke-WebRequest https://www.python.org/ftp/python/3.7.4/python-3.7.4-amd64.exe -OutFile python-374.exe`<br/>
`RUN python-374.exe /quiet InstallAllUsers=1 PrependPath=1 Include_test=0 TargetDir=C:\Python`<br/>
`RUN pip install -U oletools`<br/>
`RUN mkdir C:\olescan`<br/>
`RUN powershell [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; \`<br/>
 `Invoke-WebRequest https://github.com/Rices/olescan/raw/master/oletriage/bin/Debug/Debug.zip -OutFile C:\olescan\olescan.zip; \`<br/>
 `Expand-Archive -LiteralPath "C:\olescan\olescan.zip" -DestinationPath "C:\olescan" -Force`<br/>
`RUN powershell $oldpath = (Get-ItemProperty -Path 'Registry::HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Session Manager\Environment' -Name PATH).path; \`<br/>
 `$newpath = $oldpath + ';c:\olescan'; \`<br/>
 `Set-ItemProperty -Path 'Registry::HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Session Manager\Environment' -Name PATH -Value $newPath`
***
### Manual Setup
1. Logon to Windows 10 or Windows Server 2016 endpoint
2. Download python v3.7.4 (https://www.python.org/ftp/python/3.7.4/python-3.7.4-amd64.exe)
3. Custom install python with pip for all users (if necessary) ensuring a target direct of "C:\Python" or similar (only if needed by all users)
4. Install oletools via pip with the below command:<br/>
`pip install -U oletools`
5. Download (https://github.com/Rices/olescan/raw/master/oletriage/bin/Debug/Debug.zip) or build olescan project and ensure the contents are extracted to "C:\olescan" or similar directory accessible by all target users (again, if necessary)
6. Add "C:\olescan" to the system PATH environment variable. Either manually or via the below powershell command:<br/>
`powershell $oldpath = (Get-ItemProperty -Path 'Registry::HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Session Manager\Environment' -Name PATH).path; \`
 `$newpath = $oldpath + ';c:\olescan'; \`
 `Set-ItemProperty -Path 'Registry::HKEY_LOCAL_MACHINE\System\CurrentControlSet\Control\Session Manager\Environment' -Name PATH -Value $newPath`
