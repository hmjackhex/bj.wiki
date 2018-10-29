findstr /si password *.xml *.txt *.ini *.docx *.doc

nmap.exe --script smb-enum-sessions.nse -p445 192.168.6.29

reg query "HKEY_CURRENT_USER\Software\Microsoft\Terminal Server Client\Servers"

reg query "HKEY_CURRENT_USER\Software\Microsoft\Terminal Server Client\Default"


wevtutil.exe epl security "/q:*[System [(EventID=4624)]]" %computername%.evtx


wevtutil.exe qe security "/q:*[System [(EventID=4624)]]" /f:text /rd:true /c:100 > c:\sys.txt

start /wait vcredist_x86.exe /q /norestart
