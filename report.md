```markdown
# Отчет об исследовании системы

## Базовая информация
**Команда:** `lsb_release`
**Результат:**
```
Distributor ID: Ubuntu
Description:    Ubuntu 24.04.3 LTS
Release:        24.04
Codename:       noble
```

Операционная истема: Ubuntu

**Команда:** `cat /etc/os-release`
**Результат:**
```
PRETTY_NAME="Ubuntu 24.04.3 LTS"
NAME="Ubuntu"
VERSION_ID="24.04"
VERSION="24.04.3 LTS (Noble Numbat)"
VERSION_CODENAME=noble
ID=ubuntu
ID_LIKE=debian
HOME_URL="https://www.ubuntu.com/"
SUPPORT_URL="https://help.ubuntu.com/"
BUG_REPORT_URL="https://bugs.launchpad.net/ubuntu/"
PRIVACY_POLICY_URL="https://www.ubuntu.com/legal/terms-and-policies/privacy-policy"
UBUNTU_CODENAME=noble
LOGO=ubuntu-logo
```
Установленая версия: 24.04.3 LTS (Noble Numbat)

**Команда:** `uname -r`
**Результат:**
```
6.8.0-88-generic
```
Версия ядра: 6.8.0-88-generic

**Команда:** `hostnamectl`
**Результат:**
```
 Static hostname: vm-intensive
       Icon name: computer-vm
         Chassis: vm 🖴
      Machine ID: 23000007fc953c71a52adb3e843f4362
         Boot ID: 1019f2a783ef4c9089eb1a579b5606dc
  Virtualization: kvm
Operating System: Ubuntu 24.04.3 LTS              
          Kernel: Linux 6.8.0-88-generic
    Architecture: x86-64
 Hardware Vendor: Yandex
  Hardware Model: xeon-gold-6338
Firmware Version: 1.16.3-1
   Firmware Date: Tue 2014-04-01
    Firmware Age: 11y 8month 1w 4d
```
Архитектура процессора: x86-64

**Команда:** `uptime`
**Результат:**
```
17:27:58 up 1 day, 22:18,  1 user,  load average: 0.00, 0.00, 0.00
```
Сервер работает без перезагрузки: 1 день, 17 часов, 27 минут, 58 секунд

## Информация о пользователях
**Команда:** `whoami`
**Результат:**
```
aulrum
```
Вход в систему выполнен под пользователем aulrum.

**Команда:** `groups aulrum`
**Результат:**
```
aulrum : aulrum google-sudoers docker
```
Пользователь aulrum состоит в трех группах: aulrum, google-sudoers, docker.

**Команда:** `sudo -l`
**Результат:**
```
Matching Defaults entries for aulrum on vm-intensive:
    env_reset, mail_badpass, secure_path=/usr/local/sbin\:/usr/local/bin\:/usr/sbin\:/usr/bin\:/sbin\:/bin\:/snap/bin,
    use_pty

User aulrum may run the following commands on vm-intensive:
    (ALL) NOPASSWD: ALL
    (ALL : ALL) NOPASSWD: ALL
```
У пользователя aulrum есть права администратора (sudo).

**Команда:** `getent passwd`
**Результат:**
```
root:x:0:0:root:/root:/bin/bash
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
bin:x:2:2:bin:/bin:/usr/sbin/nologin
sys:x:3:3:sys:/dev:/usr/sbin/nologin
sync:x:4:65534:sync:/bin:/bin/sync
games:x:5:60:games:/usr/games:/usr/sbin/nologin
man:x:6:12:man:/var/cache/man:/usr/sbin/nologin
lp:x:7:7:lp:/var/spool/lpd:/usr/sbin/nologin
mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
news:x:9:9:news:/var/spool/news:/usr/sbin/nologin
uucp:x:10:10:uucp:/var/spool/uucp:/usr/sbin/nologin
proxy:x:13:13:proxy:/bin:/usr/sbin/nologin
www-data:x:33:33:www-data:/var/www:/usr/sbin/nologin
backup:x:34:34:backup:/var/backups:/usr/sbin/nologin
list:x:38:38:Mailing List Manager:/var/list:/usr/sbin/nologin
irc:x:39:39:ircd:/run/ircd:/usr/sbin/nologin
_apt:x:42:65534::/nonexistent:/usr/sbin/nologin
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
systemd-network:x:998:998:systemd Network Management:/:/usr/sbin/nologin
systemd-timesync:x:996:996:systemd Time Synchronization:/:/usr/sbin/nologin
dhcpcd:x:100:65534:DHCP Client Daemon,,,:/usr/lib/dhcpcd:/bin/false
messagebus:x:101:101::/nonexistent:/usr/sbin/nologin
syslog:x:102:102::/nonexistent:/usr/sbin/nologin
systemd-resolve:x:991:991:systemd Resolver:/:/usr/sbin/nologin
uuidd:x:103:103::/run/uuidd:/usr/sbin/nologin
tss:x:104:104:TPM software stack,,,:/var/lib/tpm:/bin/false
sshd:x:105:65534::/run/sshd:/usr/sbin/nologin
pollinate:x:106:1::/var/cache/pollinate:/bin/false
tcpdump:x:107:108::/nonexistent:/usr/sbin/nologin
landscape:x:108:109::/var/lib/landscape:/usr/sbin/nologin
fwupd-refresh:x:990:990:Firmware update daemon:/var/lib/fwupd:/usr/sbin/nologin
polkitd:x:989:989:User for polkitd:/:/usr/sbin/nologin
unscd:x:109:112::/var/lib/unscd:/usr/sbin/nologin
aulrum:x:1000:1000::/home/aulrum:/bin/bash
postgres:x:110:114:PostgreSQL administrator,,,:/var/lib/postgresql:/bin/bash
```
В системе есть еще пользователи (сервисные, системные):
  oot, daemon, bin, sys, sync, games, man, lp, mail, news,
  uucp, proxy, www-data, backup, list, irc, _apt, nobody,
  systemd-network, systemd-timesync, dhcpcd, messagebus,
  syslog, systemd-resolve, uuidd, tss, sshd, pollinate,
  tcpdump, landscape, fwupd-refresh, polkitd, unscd, postgres. 

## Информация о дисках и файловой системе
**Команда:** `tree -L 1 /`
**Результат:**
```
/
├── bin -> usr/bin
├── bin.usr-is-merged
├── boot
├── dev
├── etc
├── home
├── lib -> usr/lib
├── lib.usr-is-merged
├── lib64 -> usr/lib64
├── lost+found
├── media
├── mnt
├── opt
├── proc
├── root
├── run
├── sbin -> usr/sbin
├── sbin.usr-is-merged
├── srv
├── sys
├── tmp
├── usr
└── var
```
Файловая система Linux организована в виде единого иерархического дерева, 
начинающегося в корне /, где все устройства, диски и каталоги монтируются как части этого дерева.

Основные директории в корне: /, /bin, /sbin, /usr, /lib, /etc, /home, /root,
/var, /tmp, /dev, /proc, /sys, /mnt, /media, /opt, /run

**Команда:** `df -h`
**Результат:**
```
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           392M  1.1M  391M   1% /run
/dev/vda1        97G  3.3G   93G   4% /
tmpfs           2.0G  1.1M  2.0G   1% /dev/shm
tmpfs           5.0M     0  5.0M   0% /run/lock
/dev/vda15      599M  6.2M  593M   2% /boot/efi
tmpfs           392M  8.0K  392M   1% /run/user/1000
```

/dev/vda1: Занято 3.3G, Свободно 93G;
/dev/vda15: Занято 6.2M, Свободно 593M.

**Команда:** `lsblk`
**Результат:**
```
NAME    MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
vda     253:0    0  100G  0 disk 
├─vda1  253:1    0 99.4G  0 part /
├─vda14 253:14   0    4M  0 part 
└─vda15 253:15   0  600M  0 part /boot/efi
```
В системе подключен единственный диск - vda (/dev/vda)

**Команда:** `mount`
**Результат:**
```
sysfs on /sys type sysfs (rw,nosuid,nodev,noexec,relatime)
proc on /proc type proc (rw,nosuid,nodev,noexec,relatime)
udev on /dev type devtmpfs (rw,nosuid,relatime,size=1984828k,nr_inodes=496207,mode=755,inode64)
devpts on /dev/pts type devpts (rw,nosuid,noexec,relatime,gid=5,mode=620,ptmxmode=000)
tmpfs on /run type tmpfs (rw,nosuid,nodev,noexec,relatime,size=400888k,mode=755,inode64)
/dev/vda1 on / type ext4 (rw,relatime,discard,errors=remount-ro,commit=30)
securityfs on /sys/kernel/security type securityfs (rw,nosuid,nodev,noexec,relatime)
tmpfs on /dev/shm type tmpfs (rw,nosuid,nodev,inode64)
tmpfs on /run/lock type tmpfs (rw,nosuid,nodev,noexec,relatime,size=5120k,inode64)
cgroup2 on /sys/fs/cgroup type cgroup2 (rw,nosuid,nodev,noexec,relatime,nsdelegate,memory_recursiveprot)
pstore on /sys/fs/pstore type pstore (rw,nosuid,nodev,noexec,relatime)
bpf on /sys/fs/bpf type bpf (rw,nosuid,nodev,noexec,relatime,mode=700)
systemd-1 on /proc/sys/fs/binfmt_misc type autofs (rw,relatime,fd=32,pgrp=1,timeout=0,minproto=5,maxproto=5,direct,pipe_ino=2352)
hugetlbfs on /dev/hugepages type hugetlbfs (rw,nosuid,nodev,relatime,pagesize=2M)
mqueue on /dev/mqueue type mqueue (rw,nosuid,nodev,noexec,relatime)
debugfs on /sys/kernel/debug type debugfs (rw,nosuid,nodev,noexec,relatime)
tracefs on /sys/kernel/tracing type tracefs (rw,nosuid,nodev,noexec,relatime)
fusectl on /sys/fs/fuse/connections type fusectl (rw,nosuid,nodev,noexec,relatime)
configfs on /sys/kernel/config type configfs (rw,nosuid,nodev,noexec,relatime)
/dev/vda15 on /boot/efi type vfat (rw,relatime,fmask=0077,dmask=0077,codepage=437,iocharset=iso8859-1,shortname=mixed,errors=remount-ro)
binfmt_misc on /proc/sys/fs/binfmt_misc type binfmt_misc (rw,nosuid,nodev,noexec,relatime)
tmpfs on /run/user/1000 type tmpfs (rw,nosuid,nodev,relatime,size=400888k,nr_inodes=100222,mode=700,uid=1000,gid=1000,inode64)
```

Дополнительных точек монтирования нет. Есть только стандартные системные файловые системы и основные разделы / и /boot/efi.

## Информация о памяти и производительности
**Команда:** `free -h`
**Результат:**
```
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       525Mi       1.6Gi        15Mi       2.0Gi       3.3Gi
Swap:             0B          0B          0B
```
Всего оперативки: 3.8Gi
Используется: 469Mi
Swap на машине отсутствует.

**Команда:** `ps -eo comm,%cpu --sort=-%cpu | head -5`
**Результат:**
```
COMMAND         %CPU
containerd       0.0
systemd          0.0
multipathd       0.0
dockerd          0.0
```
Потребляют больше всего CPU: containerd, systemd, multipathd, dockerd

**Команда:** `ps -eo comm,%mem --sort=-%mem | head -5`
**Результат:**
```
COMMAND         %MEM
dockerd          1.9
systemd-journal  1.2
containerd       1.1
postgres         0.7
```
Потребляют больше всего MEM: dockerd, systemd-journal, containerd, postgres

**Команда:** `uptime`
**Результат:**
```
18:15:28 up 1 day, 23:06,  1 user,  load average: 0.00, 0.00, 0.00
```
Средняя загрузка (LA): за 1 минуту - 0.00, за 5 - 0.00, за 15 - 0.00. Сервер простаивает.

## Информация о сети
**Команда:** `ss -tuln`
**Результат:**
```
Netid      State       Recv-Q      Send-Q               Local Address:Port             Peer Address:Port      Process      
udp        UNCONN      0           0                       127.0.0.54:53                    0.0.0.0:*                      
udp        UNCONN      0           0                    127.0.0.53%lo:53                    0.0.0.0:*                      
udp        UNCONN      0           0                 10.130.0.13%eth0:68                    0.0.0.0:*                      
tcp        LISTEN      0           4096                    127.0.0.54:53                    0.0.0.0:*                      
tcp        LISTEN      0           200                      127.0.0.1:5432                  0.0.0.0:*                      
tcp        LISTEN      0           4096                       0.0.0.0:22                    0.0.0.0:*                      
tcp        LISTEN      0           4096                 127.0.0.53%lo:53                    0.0.0.0:*                      
tcp        LISTEN      0           4096                          [::]:22                       [::]:*                      
tcp        LISTEN      0           200                          [::1]:5432                     [::]:*      
```
Открыты и слушаются порты: 
TCP: 22, 53, 5432;
UDP: 53, 68.
```
