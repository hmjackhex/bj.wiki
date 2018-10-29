vim /etc/apt/sources.list

deb http://mirrors.aliyun.com/kali kali-rolling main non-free contrib
deb-src http://mirrors.aliyun.com/kali kali-rolling main non-free contrib

sudo apt-key adv --keyserver keyserver.ubuntu.com --recv-keys 7D8D0BF6


apt-get update && apt-get upgrade

apt-get -f install metasploit-framework

apt-get install proxychains

vim /etc/proxychains.conf

msfconsole
