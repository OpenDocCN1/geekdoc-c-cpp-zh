```
root:$2y$07$nGdScSs1tKqKUgP8FaLc8hf1Vlm09mGex.sd/gLu/hV6SAu/MZdeoYob808GPF55JzUeM5n5FQr2A :13779:0:99999:7:::
daemon:*:15775:0:99999:7:::
bin:*:15775:0:99999:7:::
sys:*:15775:0:99999:7:::
sync:*:15775:0:99999:7:::
games:*:15775:0:99999:7:::
man:*:15775:0:99999:7:::
lp:*:15775:0:99999:7:::
mail:*:15775:0:99999:7:::
news:*:15775:0:99999:7:::
uucp:*:15775:0:99999:7:::
proxy:*:15775:0:99999:7:::
www-data:*:15775:0:99999:7:::
backup:*:15775:0:99999:7:::
list:*:15775:0:99999:7:::
irc:*:15775:0:99999:7:::
gnats:*:15775:0:99999:7:::
nobody:*:15775:0:99999:7:::
systemd-network:*:15775:0:99999:7:::
systemd-resolve:*:15775:0:99999:7:::
messagebus:*:15775:0:99999:7:::
_apt:*:15775:0:99999:7:::
uuidd:*:15775:0:99999:7:::
dnsmasq:*:15775:0:99999:7:::
sshd:*:15775:0:99999:7:::
polkitd:*:15775:0:99999:7:::
saned:*:15775:0:99999:7:::
usbmux:*:15775:0:99999:7:::
rtkit:*:15775:0:99999:7:::
debian-tor:*:15775:0:99999:7:::
pulse:*:15775:0:99999:7:::
colord:*:15775:0:99999:7:::
geoclue:*:15775:0:99999:7:::
hplip:*:15775:0:99999:7:::

fabric -l

[1] List Hosts
[2] Run Command
[3] Open Shell
[4] Exit

Fabric - S 2

ID | Host | Status
0 | root@192.168.56.101:22 | 07/17/14 up 10:40, 2 users, load average: 0.05, 0.03, 0.05
1 | root@192.168.56.102:22 | 07/17/14 up 10:40, 2 users, load average: 0.05, 0.03, 0.05

Host: 1
[root@192.168.56.101:22] Executing task 'open_shell'
Last login: Wed Jul 9 07:17:44 2014 from 192.168.56.1
root@kali:~#
root@kali:~# logout
logout

[1] List Hosts
[2] Run Command
[3] Open Shell
[4] Exit

Fabric - S 3

CityPython fabfile.py
[root@192.168.56.101:22] Executing task 'run_command'
[root@192.168.56.102:22] Executing task 'run_command'

[6] List Hosts
[2] Exit

Fabric - S 1

ID | Host | Status
0 | root@192.168.56.101:22 | 07/17/14 up 10:40, 2 users, load average: 0.05, 0.03, 0.05
1 | root@192.168.56.102:22 | 07/17/14 up 10:40, 2 users, load average: 0.05, 0.03, 0.05

Command: sudo cat /etc/shadow
hosts (eg 0 | 1 | all)
[root@192.168.56.101:22] Executing task 'run_command'
[root@192.168.56.102:22] Executing task 'run_command'
[root@192.168.56.101:22] sudo cat /etc/shadow
[root@192.168.56.102:22] sudo cat /etc/shadow

root:$2y$07$nGdScSs1tKqKUgP8FaLc8hf1Vlm09mGex.sd/gLu/hV6SAu/MZdeoYob808GPF55JzUeM5n5FQr2A :13779:0:99999:7:::
daemon:*:15775:0:99999:7:::
bin:*:15775:0:99999:7:::
sys:*:15775:0:99999:7:::
sync:*:15775:0:99999:7:::
games:*:15775:0:99999:7:::
man:*:15775:0:99999:7:::
lp:*:15775:0:99999:7:::
mail:*:15775:0:99999:7:::
news:*:15775:0:99999:7:::
uucp:*:15775:0:99999:7:::
proxy:*:15775:0:99999:7:::
www-data:*:15775:0:99999:7:::
backup:*:15775:0:99999:7:::
list:*:15775:0:99999:7:::
irc:*:15775:0:99999:7:::
gnats:*:15775:0:99999:7:::
nobody:*:15775:0:99999:7:::
systemd-network:*:15775:0:99999:7:::
systemd-resolve:*:15775:0:99999:7:::
messagebus:*:15775:0:99999:7:::
_apt:*:15775:0:99999:7:::
uuidd:*:15775:0:99999:7:::
dnsmasq:*:15775:0:99999:7:::
sshd:*:15775:0:99999:7:::
polkitd:*:15775:0:99999:7:::
saned:*:15775:0:99999:7:::
usbmux:*:15775:0:99999:7:::
rtkit:*:15775:0:99999:7:::
debian-tor:*:15775:0:99999:7:::
pulse:*:15775:0:99999:7:::
colord:*:15775:0:99999:7:::
geoclue:*:15775:0:99999:7:::
hplip:*:15775:0:99999:7:::

root@192.168.56.101:22]: sudo cat /etc/shadow
```

You will see that you were able to gain control of all the machines that you have access to.