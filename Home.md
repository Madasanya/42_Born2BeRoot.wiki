Welcome to the 42_Born2BeRoot wiki!

# Link collection

## General
### Vi editor:
http://www.inf.fu-berlin.de/lehre/WS98/brueckenkurs/skript/node9.html
https://www.thomas-krenn.com/de/wiki/Vi_Editor_Tipps_und_Tricks
### Nano editor
https://www.debinux.de/2014/11/copy-paste-mit-nano/

## Virtual Machine: General
https://www.wintotal.de/virtuelle-maschine-windows-10/

## Dynamic memory
https://www.veeam.com/blog/hyper-v-dynamic-memory-managing-vm-ram.html

## Debian vs CentOS
CentOS vs Debian are two flavors of Linux operating systems. CentOS, as said above, is a Linux distribution. It is free and open-source. It is enterprise-class – industries can use meaning for server building; it is supported by a large community and is functionally supported by its upstream source, Red Hat Enterprise Linux. Debian is a Unix like computer operating system that is made up of open source components. It is built and supported by a group of individuals who are under the Debian project. Debian uses Linux as its Kernel. Fedora, CentOS, Oracle Linux are all different distribution from Red Hat Linux and are variant of RedHat Linux. Ubuntu, Kali, etc., are variant of Debian. CentOS vs Debian both are used as internet servers or web servers like web, email, FTP, etc.

Aus <https://www.educba.com/centos-vs-debian/> 

## Key differences between CentOS and Debian
Both servers are popular choices in the market; let us discuss some of the major difference:
* One should pick Debian as it generally has more up to date packages and because it is easier to upgrade to a newer version. A lot of people have started their GNU/Linux journey with Red Hat Linux, and they have always used CentOS and Fedora on their Desktop.
* If one is more used to CentOS and is more accustomed to working with it or have been using it for a long, then there is no real reason to migrate to Debian. CentOS vs Debian are both the best options one can have when choosing a GNU/Linux distribution to install on their web server or any other server.
* There is one more thing that one should keep in mind when installing a Web Server. If this server is going to be used as a reseller tool, he/she may want to install a tool called cPanel, and in such a case going with CentOS is recommended, as it is officially supported.  

Aus <https://www.educba.com/centos-vs-debian/> 

## Debian Installation
https://debian-handbook.info/browse/de-DE/stable/sect.installation-steps.html

## AppArmor
### What is AppArmor:
AppArmor is a Mandatory Access Control framework. When enabled, AppArmor confines programs according to a set of rules that specify what files a given program can access. This proactive approach helps protect the system against both known and unknown vulnerabilities.

Aus <https://wiki.debian.org/AppArmor> 

###Enable AppArmor
If you are using Debian 10 "Buster" or newer, AppArmor is enabled by default so you can skip this step.

Aus <https://wiki.debian.org/AppArmor/HowToUse>

## Partitioning:
### Logical Volume Management
Logical Volume Management ist eine Abstraktionsschicht zwischen Festplatten(partitionen) und Dateisystemen. Partitionen werden als sog. Physical Volumes einer Volume Group hinzugefügt und werden für die Speicherung der Daten verwendet. Der einer Volume Group zugeordnete Speicherplatz wird in Logical Volumes unterteilt, auf denen die Dateisysteme (bis auf /boot) und Swap erzeugt werden. Logical Volumes können nachträglich in der Größe verändert werden. Die Aufteilung in die darunterliegenden Physical Volumes ist dabei irrelevant, diese können sich sogar auf unterschiedlichen Festplatten befinden.
Mit dm-crypt lassen sich Geräte transparent ver- und entschlüsseln. Im Zusammenspiel mit LVM lässt sich so ein nahezu komplett verschlüsseltes System realisieren: das entschlüsselte Gerät wird als Physical Volume verwendet, daraus eine Volume Group erzeugt und in dieser Logical Volumes für die Dateisysteme und Swap. Einzig /boot verbleibt unverschlüsselt. Mit der LUKS-Erweiterung lassen sich Schlüssel bequem verwalten.

Aus <https://wiki.debianforum.de/Mini-Howto:_Logical_Volume_Management_und_Verschl%C3%BCsselung> 

https://wiki.ubuntuusers.de/Logical_Volume_Manager/

### Further basics on partitioning:
https://wiki.debian.org/LVM
https://wiki.debian.org/LVM#Encrypted_LVM

### Virtual storage:
https://www.virtualbox.org/manual/ch05.html

### Video for beginners:
Debian Linux Installation Using LVM Partitioning
https://www.youtube.com/watch?v=8rHhVz6ft3k

### Debian Guide for Partitioning:
https://debian-handbook.info/browse/de-DE/stable/sect.installation-steps.html

https://techencyclopedia.wordpress.com/2020/04/21/debian-10-manual-partition-for-boot-swap-root-home-tmp-srv-var-var-mail-var-log/

https://www.google.com/search?q=debian+manual+partitioning+on+installation+beginners&sxsrf=ALeKk02T6GTEcuM4PQK4J8hz4oEcpsIfRg%3A1626215679013&ei=_xTuYNA0toH27w_SmJqYCw&oq=debian+manual+partitioning+on+installation+beginners&gs_lcp=Cgdnd3Mtd2l6EAMyBQgAEM0CMgUIABDNAkoECEEYAFDHXFiAlgFgsJwBaABwAngAgAG2AYgB7wuSAQQxMy4zmAEAoAEBqgEHZ3dzLXdpesABAQ&sclient=gws-wiz&ved=0ahUKEwiQsIC_jeHxAhW2gP0HHVKMBrMQ4dUDCA4&uact=5#kpvalbx=_FBXuYL7iC_OC9u8P9NuowAY19

## Packaging Tools
### Apt vs Aptitude
[Apt vs. Aptitude Command: A Definitive Guide | FOSS Linux](https://www.fosslinux.com/43884/apt-vs-aptitude.htm)

### Apt vs apt-get
https://itrig.de/index.php?/archives/2316-apt-vs.-apt-get-Was-ist-der-Unterschied.html

## Sudo
### ‘su’ Vs ‘sudo’
‘su‘ forces you to share your root password to other users whereas ‘sudo‘ makes it possible to execute system commands without root password. ‘sudo‘ lets you use your own password to execute system commands i.e., delegates system responsibility without root password.
What is ‘sudo’?
‘sudo‘ is a root binary setuid, which executes root commands on behalf of authorized users and the users need to enter their own password to execute system command followed by ‘sudo‘.

Aus <https://www.tecmint.com/su-vs-sudo-and-how-to-configure-sudo-in-linux/> 

### For difference between su and su -
https://www.linuxquestions.org/questions/linux-software-2/lvm-commands-not-found-743062/

### Sudo installation:
`apt-get update`

Aus <https://superuser.com/questions/1187331/unable-to-locate-package-sudo-when-i-try-to-install-sudo-on-new-debian> 

`apt-get install sudo`

Aus <https://praxistipps.chip.de/debian-sudo-command-not-found-daran-liegts_95858>

### Strong configuration for sudo group:
Enter command `su root` to switch to root user
Enter command `visudo` to enter the etc/sudoers file
(additional information: https://www.garron.me/en/linux/visudo-command-sudoers-file-sudo-default-editor.html and also https://www.sudo.ws/man/1.8.13/sudoers.man.html)  
Change the file as follows:

![image](https://github.com/Madasanya/42_Born2BeRoot/assets/64751701/790ea401-26d0-4892-afa8-cfe8252d954d)
-> to save press ctrl + o
-> to exit press ctrl + x

See also:  
[10 Useful Sudoers Configurations for Setting 'sudo' in Linux (tecmint.com)](https://www.tecmint.com/sudoers-configurations-for-setting-sudo-in-linux/)

In the end create in /var/log the folder sudo with "mkdir sudo" and the repsective file with "touch sudo.log"

### Additional Information:
https://www.tecmint.com/su-vs-sudo-and-how-to-configure-sudo-in-linux/

To have a look at the i.e. path variable use the command `env`. If you want to see the changes made for the sudo user, you need the commend `sudo env`
https://unix.stackexchange.com/questions/83191/how-to-make-sudo-preserve-path

Checking for path variables `echo "${PATH//:/$'\n'}"`

Aus <https://www.cyberciti.biz/faq/howto-print-path-variable/> 

oder `echo "$PATH" | tr ":" "\n" | nl`

Aus <https://www.cyberciti.biz/faq/howto-print-path-variable/> 


Save solution is `sudo env | grep PATH`

## TTY
### General
https://www.howtogeek.com/428174/what-is-a-tty-on-linux-and-how-to-use-the-tty-command/

### Active Terminals
To check for active terminals use the command `who`  
https://www.howtogeek.com/428174/what-is-a-tty-on-linux-and-how-to-use-the-tty-command/

### Kill tty windows
https://www.crybit.com/kill-unwanted-tty-unix/

###Switch between tty's
https://ostechnix.com/how-to-switch-between-ttys-without-using-function-keys-in-linux/

## Ufw
`vi /etc/apt/sources.list`  

Insert as decribed: https://wiki.debianforum.de/Sources.list
```console
# 
# deb cdrom:[Debian GNU/Linux 10.10.0 _Buster_ - Official amd64 NETINST 20210619-16:11]/ buster main

#deb cdrom:[Debian GNU/Linux 10.10.0 _Buster_ - Official amd64 NETINST 20210619-16:11]/ buster main 

deb http://ftp.de.debian.org/debian stable main contrib non-free
deb-src http://ftp.de.debian.org/debian stable main contrib non-free

deb http://security.debian.org/ stable/updates main contrib non-free
deb-src http://security.debian.org/ stable/updates main contrib non-free

# This system was installed using small removable media
# (e.g. netinst, live or single CD). The matching "deb cdrom"
# entries were disabled at the end of the installation process.
# For information about how to configure apt package sources,
# see the sources.list(5) manual.
```
`Sudo apt update && sudo apt upgrade -y`  

`Sudo apt install ufw`  

### UFW settings
https://linuxize.com/post/how-to-setup-a-firewall-with-ufw-on-debian-10/

## SSH
### Basics
[SSH Essentials: Working with SSH Servers, Clients, and Keys | DigitalOcean](https://www.digitalocean.com/community/tutorials/ssh-essentials-working-with-ssh-servers-clients-and-keys)

### Configure SSH
[How To Install and Enable SSH Server on Debian 10 (devconnected.com)](https://devconnected.com/how-to-install-and-enable-ssh-server-on-debian-10/)

Log in from vscode with ssh and normal user with `ssh -p 4242 mamuller@192.168.178.80`  
Log off via ´exit`

## Change hostname
https://www.cyberciti.biz/faq/how-to-change-hostname-on-debian-10-linux/

## User Groups and Password Setups
### Creating users and groups in the command line
https://www.techrepublic.com/article/how-to-create-users-and-groups-in-linux-from-the-command-line/
https://linuxize.com/post/how-to-list-users-in-linux/
https://www.cyberciti.biz/faq/linux-show-groups-for-user/

### Password settings / quality:
https://linux.die.net/man/8/pam_pwquality

### Additional Information
https://superuser.com/questions/615626/is-it-possible-to-set-user-password-policy-based-on-group-membership-in-linux

### For expiration dates etc
https://computingforgeeks.com/configure-user-password-aging-expiry-policy-in-linux/

## Bash Script
### General
https://wiki.ubuntuusers.de/Shell/Bash-Skripting-Guide_f%C3%BCr_Anf%C3%A4nger/  

Combination of multiple bash commands:  
https://unix.stackexchange.com/questions/64736/combine-the-output-of-two-commands-in-bash  

Variables in bash scripts:  
https://www.cyberciti.biz/faq/unix-linux-bsd-appleosx-bash-assign-variable-command-output/  

Awk:  
https://www.gnu.org/software/gawk/manual/gawk.html#Fields  

### Architecture:
https://unix.stackexchange.com/questions/12453/how-to-determine-linux-kernel-architecture
Man uname:  
https://www.ibm.com/docs/de/aix/7.1?topic=u-uname-command

### Physical CPU:
https://www.google.com/search?q=get+cpu+physical+shell+command&oq=get+cpu+pysical+shell&aqs=chrome.1.69i57j33i10i160l2.8470j0j7&sourceid=chrome&ie=UTF-8
https://www.cyberciti.biz/faq/linux-get-number-of-cpus-core-command/
https://landoflinux.com/linux_lvm_command_examples.html

### vCPU:
https://www.tecmint.com/check-linux-cpu-information/
https://webhostinggeeks.com/howto/how-to-display-the-number-of-processors-vcpu-on-linux-vps/  
Man proc/cpuinfo:  
https://linuxwiki.de/proc/cpuinfo  
Logical processor vs virtual CPU (vCPU):  
https://social.technet.microsoft.com/Forums/sqlserver/en-US/792b2050-0cc0-4351-a9ce-2d0a7b83fd8f/logical-processors-vcpu?forum=winserverhyperv


## #Memory Usage, Disk usage, CPU Load:
https://unix.stackexchange.com/questions/119126/command-to-display-memory-usage-disk-usage-and-cpu-load  
Man `free`:  
https://man7.org/linux/man-pages/man1/free.1.html  
Mebibyte:  
https://de.wiktionary.org/wiki/Mebibyte  
Man `df`:  
https://linuxcommand.org/lc3_man_pages/df1.html
Man `top`:  
https://man7.org/linux/man-pages/man1/top.1.html  
Load usage values of top (the first row):  
https://www.ibm.com/support/pages/what-are-three-numbers-follow-load-average-uptime-section-cast-iron-command-line-interface-cli-command-stat-show-all

### Last boot:
https://www.cyberciti.biz/tips/linux-last-reboot-time-and-date-find-out.html  
Man `who`:  
https://man7.org/linux/man-pages/man1/who.1.html

### LVM use:
https://askubuntu.com/questions/202613/how-do-i-check-whether-i-am-using-lvm  
Man `lvdisplay`:  
https://man7.org/linux/man-pages/man8/lvdisplay.8.html

### Connexions TCP (use ss instead of netstat):
https://serverfault.com/questions/527875/how-do-i-get-the-number-of-currently-established-tcp-connections-for-a-specifi  
https://unix.stackexchange.com/questions/67150/getting-current-tcp-connection-count-on-a-system  
Man `ss`:  
https://man7.org/linux/man-pages/man8/ss.8.html  
https://www.linux.com/topic/networking/introduction-ss-command/  
Additional information for the differnce of estabilshed and listening of tcp connection:  
https://askubuntu.com/questions/854354/difference-between-established-and-listening

### User log:
https://www.computerhope.com/issues/ch001649.htm

### Wall command:
https://www.howtoforge.com/linux-wall-command/  
https://man7.org/linux/man-pages/man1/wall.1.html  

### Additional Information
Remove the unecessary newlines from the output file:  
https://unix.stackexchange.com/questions/304389/remove-newline-character-just-every-n-lines  
Man `paste`:  
https://linux.die.net/man/1/paste  
https://www.geeksforgeeks.org/paste-command-in-linux-with-examples/

## Script
```bash
#!/bin/sh

{ echo "#Architecture: " && uname -a; } > ~/../wall.output
{ echo "#CPU physical: " && nproc; } >> ~/../wall.output
echo "#vCPU: " >> ~/../wall.output
cat /proc/cpuinfo | grep processor | wc -l >> ~/../wall.output
echo "#Memory Usage: " >> ~/../wall.output
free -m | awk 'NR==2{printf "%s/%sMB (%.2f%%)\n", $3,$2,$3*100/$2 }' >> ~/../wall.output
echo "#Disk Usage: " >> ~/../wall.output
df -h | awk '$NF=="/"{printf "%d/%dGB (%s)\n", $3,$2,$5}' >> ~/../wall.output
echo "#CPU Load: " >> ~/../wall.output
top -bn1 | grep load | awk '{printf "%.2f%%\n", $(NF-2)}' >> ~/../wall.output
echo "#Last boot: " >> ~/../wall.output
who -b | awk '{printf "%s %s\n", $3, $4}' >> ~/../wall.output
echo "#LVM use: " >> ~/../wall.output
i=$(lvdisplay | grep available | wc -l)
if [ $i -gt 0 ]
then  echo "Yes" >> ~/../wall.output
else echo "No" >> ~/../wall.output
fi
j=$(ss -an | grep tcp | grep ESTAB | wc -l)
echo "#Connexions TCP: $j " >> ~/../wall.output
echo "ESTABLISHED" >> ~/../wall.output
{ echo "#User log: " && who | wc -l;} >> ~/../wall.output
{ echo -n "#Network: IP " && ip address | awk  -v ORS=" " 'NR==9{printf "%s", $2}' && echo "" && ip address | awk  -v ORS="" 'NR==8{printf "(%s", $2}' && echo  ")";} >> ~/../wall.output
k=$(cat /var/log/sudo/sudo.log | grep COMMAND | wc -l)
echo "#Sudo: $k" >> ~/../wall.output
echo "cmd" >> ~/../wall.output
paste -d ' ' - -  < ~/../wall.output > ~/../wall2.output
wall ~/../wall2.output
```

## Cron jobs
For root user use `crontab -e` or `crontab -u root -e`  
https://www.cyberciti.biz/faq/how-do-i-add-jobs-to-cron-under-linux-or-unix-oses/  
For correct notation:  
https://crontab.guru/#*_*_*_*_*  
Problem solving for @reboot:  
https://stackoverflow.com/questions/38465751/reboot-is-not-working-in-cron  
Path of cronjobs for error handling:  
https://unix.stackexchange.com/questions/196009/location-of-the-crontab-file  
To get the current directory (as shell scripts with cron need an absolute path) use `pwd`  
https://mirrors.tripadvisor.com/centos-vault/3.5/docs/html/rhel-sbs-en-3/s1-navigating-pwd.html

## Additional Information
Subnet Mask cheat sheet:  
https://www.aelius.com/njh/subnet_sheet.html  
Ip calculator:  
http://jodies.de/ipcalc?host=10.12.239.124&mask1=16&mask2=  
Netmask:  
https://de.wikipedia.org/wiki/Netzmaske  
IP Adresses:  
https://de.wikipedia.org/wiki/IP-Adresse

## USer (Group) Management II
List all users with `cat /etc/passwd`  
Aus <https://linuxize.com/post/how-to-list-users-in-linux/> 

Add user with `useradd USERNAME`
Change user shell:  
https://www.tecmint.com/change-a-users-default-shell-in-linux/  
User password location (encrypted):  
https://www.cyberciti.biz/faq/where-are-the-passwords-of-the-users-located-in-linux/  
Reste User Password with `passwd USERNAME`  
Show groups of a user via `groups USERNAME`  
All groups on system in can be found in _/etc/group_  
Add group with `groupadd GROUPNAME`  
Assign user to group via `usermod -G GROUPNAME USERNAME`  
Aus <https://www.cyberciti.biz/faq/linux-show-groups-for-user/> 

## Bonus:
https://www.digitalocean.com/community/tutorials/how-to-install-mariadb-on-ubuntu-20-04-de
https://wiki.ubuntuusers.de/chmod/
https://wiki.ubuntuusers.de/Rechte/
https://wiki.ubuntuusers.de/fstab/
https://discourse.ubuntu.com/t/security-users/11881
https://www.how2shout.com/linux/install-wordpress-on-lighttpd-web-server-ubuntu/
https://kinsta.com/de/wissensdatenbank/was-ist-localhost/
https://docs.ventuscloud.eu/docs/tutorials/install-wordpress
https://www.tecmint.com/find-linux-server-public-ip-address/
https://www.inmotionhosting.com/support/security/open-a-port-in-ufw/
https://kb.worldstream.com/?p=541
https://www.arubacloud.com/tutorial/how-to-install-lighttpd-web-server-on-ubuntu-18-04.aspx

### Bonus service installed (Arpwatch)
Documentation arpwatch:  
https://linux.die.net/man/8/arpwatch  
https://www.tecmint.com/monitor-ethernet-activity-in-linux/  

Arpwatch:  
https://www.tecmint.com/monitor-ethernet-activity-in-linux/

### Information in MariaDB

http://145.253.3.148/h2s  
Show databases:
1. `mysql`
2. `show databases;`
3. `use DATABASENAME;`
4. `show tables;`
5. `exit`






