# Ubuntu Cheatsheet

A practical, copy-paste reference for the Ubuntu terminal. Written for **Ubuntu 24.04 LTS and 26.04 LTS**, but nearly everything here works on any systemd-based Debian/Ubuntu release.

> **Conventions**
> - Commands that need root are shown with `sudo`.
> - `<angle brackets>` are placeholders — replace them, don't type them.
> - `$(...)` runs the inner command first.
> - Every section links back to the [Table of Contents](#table-of-contents).

---

# Table of Contents

- [Getting System Info](#getting-system-info)
- [Package Management](#package-management)
  - [apt](#apt)
  - [dpkg](#dpkg)
  - [snap](#snap)
  - [Apt Lock Error](#apt-lock-error)
- [Files and Navigation](#files-and-navigation)
- [Reading and Searching](#reading-and-searching)
  - [Reading Files](#reading-files)
  - [find](#find)
  - [grep](#grep)
  - [Text Processing](#text-processing)
- [Users, Groups, Permissions](#users-groups-permissions)
  - [Users](#users)
  - [Groups](#groups)
  - [Permissions](#permissions)
  - [Octal Permissions](#octal-permissions)
  - [Preserve Group Permissions](#preserve-group-permissions)
- [Processes and Resources](#processes-and-resources)
- [Disk and Storage](#disk-and-storage)
- [Networking](#networking)
  - [Addresses and Routes](#addresses-and-routes)
  - [Ports and Connections](#ports-and-connections)
  - [DNS](#dns)
  - [Downloading Files](#downloading-files)
  - [Wi-Fi and Connections](#wi-fi-and-connections)
  - [Netplan](#netplan)
  - [Firewall (ufw)](#firewall-ufw)
- [Services, Timers and Logs](#services-timers-and-logs)
  - [systemctl](#systemctl)
  - [journalctl](#journalctl)
  - [Timers](#timers)
  - [cron](#cron)
- [SSH and Remote Access](#ssh-and-remote-access)
  - [Connecting](#connecting)
  - [Keys](#keys)
  - [The SSH Config File](#the-ssh-config-file)
  - [scp and rsync](#scp-and-rsync)
- [Archives and Compression](#archives-and-compression)
- [Git](#git)
- [Docker](#docker)
- [Databases](#databases)
  - [MySQL and MariaDB](#mysql-and-mariadb)
  - [PostgreSQL](#postgresql)
- [Bash and Scripting](#bash-and-scripting)
- [Security and Updates](#security-and-updates)
- [Troubleshooting](#troubleshooting)
- [Quick Reference](#quick-reference)
- [Linux Facts](#linux-facts)

---

# Getting System Info

**Version and host**
```bash
cat /etc/os-release          # distro name and version (always available)
hostnamectl                  # hostname, OS, kernel, architecture
lsb_release -a               # if the lsb-release package is installed
uname -a                     # kernel version
uname -r                     # kernel version only
```

**Hardware and resources**
```bash
nproc                        # number of CPU threads
lscpu                        # CPU model, cores, flags
free -h                      # memory and swap, human readable
cat /proc/meminfo            # detailed memory
lsblk -f                     # disks, partitions, filesystems, UUIDs
sensors                      # CPU temperature (package: lm-sensors)
```

**Time and locale**
```bash
date                         # current date/time
timedatectl                  # timezone, NTP sync status
sudo timedatectl set-timezone America/New_York
locale                       # current locale settings
```

**Shutdown and reboot**
```bash
shutdown -h now              # power off now
shutdown -h +10              # power off in 10 minutes
shutdown -r now              # reboot now
systemctl reboot
systemctl poweroff
```

[(Back to Top)](#table-of-contents)

---

# Package Management

## apt

`apt` is the friendly front-end to `dpkg` and is what you type at the terminal. Use `apt-get` in scripts — its output is stable and scriptable.

```bash
sudo apt update                  # refresh the package index
sudo apt upgrade                 # upgrade installed packages
sudo apt full-upgrade            # upgrade, allowing removals (kernel/DE changes)
sudo apt install <package>       # install (add -y to skip the prompt)
sudo apt remove <package>        # remove, keep config files
sudo apt purge <package>         # remove including config files
sudo apt autoremove --purge      # clean up unused dependencies
```

**Finding things**
```bash
apt search <term>                # search names and descriptions
apt show <package>               # details, version, dependencies
apt list --installed             # everything installed
apt list --upgradable            # what an upgrade would change
apt-cache policy <package>       # installed vs candidate version
dpkg -l | grep <package>         # which version is installed
```

**Hold or unhold a version** (stop it being upgraded)
```bash
sudo apt-mark hold <package>
sudo apt-mark unhold <package>
```

> Tab completion works on package names: `sudo apt install rub<TAB>`.

## dpkg

`dpkg` works with `.deb` files directly and never resolves dependencies.

```bash
sudo dpkg -i ./package.deb       # install a local .deb
sudo dpkg -r <package>           # remove
sudo apt -f install              # fix missing dependencies after dpkg -i
dpkg -L <package>                # list files a package installed
dpkg -S /path/to/file            # which package owns this file
```

## snap

Snaps are self-contained packages, installed and refreshed independently of `apt`.

```bash
snap list                        # installed snaps
sudo snap install <name>         # install (add --classic for classic confinement)
sudo snap refresh                # update all snaps
sudo snap refresh <name>         # update one
sudo snap remove <name>
```

Snap changes are automatic; see the schedule with `snap refresh --time`.

## Apt Lock Error

`Unable to lock the administration directory (/var/lib/dpkg/) is another process` means another apt process is running.

```bash
# 1. Find and wait for it (do NOT delete lock files while it runs)
ps aux | grep -E 'apt|dpkg'
sudo systemctl stop unattended-upgrades   # if it is the culprit

# 2. Only if no apt/dpkg process exists, clear stale locks
sudo rm /var/lib/apt/lists/lock
sudo rm /var/cache/apt/archives/lock
sudo dpkg --configure -a
sudo apt update
```

[(Back to Top)](#table-of-contents)

---

# Files and Navigation

```bash
pwd                          # print working directory
ls -la                       # all files, long format, hidden included
ls -lah                      # ...with human-readable sizes
cd ..                        # up one level
cd ~                         # home directory
cd -                         # previous directory
```

**Create, move, copy, delete**
```bash
mkdir <dir>                  # create a directory (-p creates parents)
touch <file>                 # create an empty file / update timestamp
cp <file> <dest>
cp -r <dir> <dest>           # recursive copy
mv <file> <dest>             # move or rename
rm <file>
rm -r <dir>                  # recursive
rm -rf <dir>                 # recursive, no prompt (be careful)
```

**Links**
```bash
ln -s /target /path/to/link  # symlink
ln /target /path/to/link     # hard link
readlink -f <link>           # resolve a symlink to its target
```

**Sizes and inspection**
```bash
du -sh <dir>                 # total size of a directory
du -sh * | sort -h           # biggest items in the current directory
stat <file>                  # timestamps, permissions, inode
file <file>                  # what kind of file is this
```

[(Back to Top)](#table-of-contents)

---

# Reading and Searching

## Reading Files

```bash
cat <file>                   # print the whole file
less <file>                  # scrollable viewer (q to quit, / to search)
head -n 20 <file>            # first 20 lines
tail -n 20 <file>            # last 20 lines
tail -f <file>               # follow a growing file (logs)
tail -f <file> | grep ERROR  # follow and filter
wc -l <file>                 # count lines
```

## find

```bash
find . -name "*.log"                     # by name
find /var -iname "*.LOG"                 # case-insensitive
find . -type f -name "*.tmp"             # files only (-type d for directories)
find . -type f -size +50M                # larger than 50 MB
find . -type f -mtime -7                 # modified in the last 7 days
find /tmp -type f -empty                 # empty files
find . -type f -name "*.bak" -delete     # delete matches
find . -type f -name "*.sh" -exec chmod +x {} \;
find . -type f -printf '%s %p\n' | sort -nr | head   # biggest files
```

## grep

Global regular expression print.

```bash
grep "pattern" <file>
grep -i "pattern" <file>             # case-insensitive
grep -rn "pattern" <dir>             # recursive, with line numbers
grep -rl "pattern" <dir>             # only filenames
grep -c "pattern" <file>             # count of matching lines
grep -w "is" <file>                  # whole words only
grep -v "pattern" <file>             # invert (lines that don't match)
grep --include=*.py -rn "import" .   # limit to file types
grep -E "error|warning" <file>       # extended regex (or egrep)
```

**Piping**
```bash
ps aux | grep nginx
journalctl -u nginx | grep -i error
```

> Prefer `pgrep nginx` / `pidof nginx` over `ps | grep` — they don't match themselves.

## Text Processing

```bash
sort <file>                  # sort lines
sort -u <file>               # sort and remove duplicates
sort -k2 -n <file>           # sort numerically on field 2
uniq -c                      # count adjacent duplicates (pipe from sort)
cut -d: -f1 /etc/passwd      # field 1, colon-delimited
awk '{print $1, $3}' <file>  # print columns 1 and 3
sed 's/old/new/g' <file>     # replace, print to stdout
sed -i 's/old/new/g' <file>  # replace in place
tr 'a-z' 'A-Z' < file      # translate characters      # translate characters
xargs                        # turn stdin into arguments
```

**Example: the 10 largest files under a directory**
```bash
find . -type f -printf '%s %p\n' | sort -nr | head -10 | awk '{printf "%.1f MB  %s\n", $1/1048576, $2}'
```

[(Back to Top)](#table-of-contents)

---

# Users, Groups, Permissions

## Users

```bash
whoami                       # current user
who                          # logged-in users
id                           # uid, gid, groups
id <user>                    # another user's ids

sudo adduser <user>          # interactive user creation (recommended)
sudo useradd -m -s /bin/bash <user>   # non-interactive
sudo usermod -aG <group> <user>       # append to a group (-a is essential)
sudo deluser <user> group <group>     # remove from a group
sudo passwd <user>           # set a password
sudo userdel -r <user>       # delete user and home directory
su - <user>                  # switch user with their environment
sudo -i                      # root shell
sudo -u <user> <command>     # run one command as another user
```

## Groups

```bash
groups                       # groups for the current user
getent group <group>         # members of a group
sudo groupadd <group>
sudo groupadd -g 900 <group> # with a specific gid
sudo groupdel <group>
cut -d: -f1 /etc/group       # list all group names
```

> Never delete a group you don't recognise — system groups control access to devices and services.

## Permissions

```bash
ls -l <file>                 # -rw-r--r-- owner group others
```

| Symbol | Meaning |
|---|---|
| `r` `w` `x` | read, write, execute |
| `-` | no permission |
| `s` | setuid/setgid |
| `t` | sticky bit (only owner can delete, e.g. `/tmp`) |

**Symbolic mode**
```bash
chmod u+x <file>             # owner can execute
chmod g+rw <file>            # group read/write
chmod o-rwx <file>           # remove all access for others
chmod -R g+rw <dir>          # recursive
chown <user>:<group> <file>  # change owner and group
chown -R <user>:<group> <dir>
chgrp <group> <file>
```

## Octal Permissions

Each digit is owner / group / others, summed from:

```
4 = read (r)
2 = write (w)
1 = execute (x)
```

| Octal | Symbolic | Meaning |
|---|---|---|
| `600` | `rw-------` | private file |
| `644` | `rw-r--r--` | normal file |
| `664` | `rw-rw-r--` | group-writable file |
| `700` | `rwx------` | private directory/script |
| `755` | `rwxr-xr-x` | executable / public directory |
| `775` | `rwxrwxr-x` | group-writable directory |
| `777` | `rwxrwxrwx` | everyone, everything (avoid) |

```bash
chmod 644 <file>
chmod 755 <script.sh>
chmod 600 ~/.ssh/id_ed25519
```

## Preserve Group Permissions

For shared directories, keep new files in the same group and keep group access intact. `g+s` sets the setgid bit so new files inherit the directory's group.

```bash
sudo chown -R deploy:www-data /var/www
sudo chmod -R g+rws /var/www
```

For a git working copy shared between users, also make git avoid mode changes:

```bash
git config core.sharedRepository group
```

[(Back to Top)](#table-of-contents)

---

# Processes and Resources

```bash
ps aux                       # every process, full detail
ps -ef                       # standard UNIX format
ps -efH                      # tree view
ps aux --sort=-%mem | head   # top memory consumers
pstree -p                    # process tree with PIDs

top                          # live view (q to quit, M sort by memory)
htop                         # friendlier top (sudo apt install htop)
top -u www-data              # one user's processes

pgrep -a nginx               # find processes by name
pidof nginx                  # pid of an exact program name
```

**Signals**
```bash
kill <pid>                   # SIGTERM (15) - ask it to stop
kill -9 <pid>                # SIGKILL - force, no cleanup
kill -HUP <pid>              # SIGHUP (1) - reload config for many daemons
pkill -f "pattern"           # kill by matching the full command line
killall nginx                # kill by exact name
```

Common signals: `1` HUP, `2` INT (Ctrl+C), `9` KILL, `15` TERM, `18` CONT, `19` STOP.

**Background jobs**
```bash
<command> &                  # run in background
jobs                         # list this shell's jobs
fg %1                        # bring job 1 to the foreground
bg %1                        # resume job 1 in the background
nohup <command> > out.log 2>&1 &   # survive logout
disown                       # detach from the shell
```

**What is using a file or port**
```bash
lsof /path/to/file           # processes with the file open
lsof -i :8080                # processes on port 8080
sudo ss -tulpn               # all listening sockets with process names
```

[(Back to Top)](#table-of-contents)

---

# Disk and Storage

```bash
df -h                        # free space per filesystem
df -hT                       # ...including filesystem type
du -sh <dir>                 # directory size
du -sh * | sort -h           # what is big here
lsblk -f                     # block devices, filesystems, UUIDs
sudo fdisk -l                # partition tables
sudo blkid                   # UUIDs and labels
findmnt                      # mounted filesystems as a tree
```

**Mount a USB drive**
```bash
lsblk                        # find the device, e.g. /dev/sdb1
sudo mkdir -p /mnt/usb
sudo mount /dev/sdb1 /mnt/usb
sudo umount /mnt/usb         # unmount before unplugging
```

**Filesystem checks and repairs** (never on a mounted filesystem)
```bash
sudo fsck -f /dev/sdb1
sudo e2fsck -f /dev/mapper/vg-root
```

**Usage by directory, sorted**
```bash
sudo du -xh --max-depth=1 / | sort -h | tail -20
```

**Images and copies**
```bash
sudo dd if=/dev/sdb of=/backup/sdb.img bs=4M status=progress   # clone a disk
sudo dd if=image.iso of=/dev/sdc bs=4M status=progress oflag=sync  # write an ISO to USB
```

> `dd` has no undo. Double-check `if=` and `of=` before pressing Enter.

[(Back to Top)](#table-of-contents)

---

# Networking

## Addresses and Routes

```bash
ip a                         # all addresses (replaces ifconfig)
ip -4 a                      # IPv4 only
ip r                         # routing table (replaces route -n)
ip link                      # interface state
ip -s link                   # with traffic counters
```

## Ports and Connections

```bash
sudo ss -tulpn               # listening TCP/UDP sockets and their processes
ss -tan state established    # established TCP connections
ss -s                        # summary counts
sudo lsof -i :22             # whatever is on port 22
```

## DNS

```bash
dig example.com              # A record
dig +short example.com
dig MX example.com
nslookup example.com         # older, still common
resolvectl status            # which DNS servers systemd-resolved uses
```

## Downloading Files

```bash
wget https://example.com/file.tar.gz
wget -O newname.tar.gz https://example.com/file.tar.gz
curl -O https://example.com/file.tar.gz          # keep remote name
curl -o newname.tar.gz https://example.com/file.tar.gz
curl -I https://example.com                      # headers only
curl -fsSL https://example.com/install.sh | bash # inspect before you run
```

## Wi-Fi and Connections

```bash
nmcli device status
nmcli device wifi list
nmcli device wifi connect "<SSID>" password "<password>"
nmcli connection show
sudo nmcli connection up "<name>"
nmcli radio wifi off
```

## Netplan

Ubuntu configures networking through YAML files in `/etc/netplan/`.

```yaml
# /etc/netplan/01-netcfg.yaml
network:
  version: 2
  ethernets:
    eth0:
      dhcp4: false
      addresses: [192.168.1.50/24]
      routes:
        - to: default
          via: 192.168.1.1
      nameservers:
        addresses: [1.1.1.1, 9.9.9.9]
```

```bash
sudo netplan try             # apply with automatic rollback on failure
sudo netplan apply
```

## Firewall (ufw)

```bash
sudo apt install ufw
sudo ufw status verbose
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow ssh           # or: allow 22/tcp
sudo ufw allow 80,443/tcp
sudo ufw allow from 192.168.1.0/24 to any port 22
sudo ufw enable              # prompts about disrupting existing ssh
sudo ufw disable
```

**Removing rules**
```bash
sudo ufw delete allow 80/tcp
sudo ufw status numbered     # then: sudo ufw delete <number>
sudo ufw reset
```

> If you change your SSH port, allow the new port *before* enabling ufw or you will lock yourself out.

[(Back to Top)](#table-of-contents)

---

# Services, Timers and Logs

## systemctl

`systemd` is the init system on every current Ubuntu release. `service` still works as a compatibility shim, but `systemctl` is the real interface.

```bash
systemctl status <unit>              # state, recent log lines
sudo systemctl start <unit>
sudo systemctl stop <unit>
sudo systemctl restart <unit>
sudo systemctl reload <unit>         # re-read config without dropping connections
sudo systemctl enable <unit>         # start at boot
sudo systemctl enable --now <unit>   # enable and start immediately
sudo systemctl disable <unit>
sudo systemctl mask <unit>           # prevent anything from starting it
```

**Inspecting units**
```bash
systemctl list-units --type=service --state=running
systemctl list-unit-files --state=enabled
systemctl list-units --failed
systemctl cat <unit>                 # the unit file as loaded
systemctl show <unit> -p MainPID
systemctl daemon-reload              # after editing a unit file
sudo systemctl edit <unit>           # drop-in override (preferred over editing)
```

## journalctl

```bash
journalctl -u <unit>             # one service
journalctl -u <unit> -f          # follow
journalctl -u <unit> --since "1 hour ago"
journalctl -b                    # this boot
journalctl -b -1                 # previous boot
journalctl -p err -b             # errors and worse, this boot
journalctl --disk-usage
sudo journalctl --vacuum-time=7d # keep only a week
```

## Timers

Timers replace most cron jobs and log to the journal like any other unit.

```bash
systemctl list-timers --all
sudo systemctl enable --now <name>.timer
systemctl status <name>.timer
```

A timer needs a matching service unit (`<name>.service`) and a `<name>.timer`:

```ini
# /etc/systemd/system/backup.timer
[Unit]
Description=Run backup every hour

[Timer]
OnCalendar=hourly
Persistent=true

[Install]
WantedBy=timers.target
```

## cron

```bash
crontab -e                   # edit your crontab
crontab -l                   # list it
sudo crontab -u <user> -l    # another user's
crontab -r                   # remove all your entries (no undo)
```

```
# m h dom mon dow  command
*/10 * * * *  /usr/bin/php /srv/app.php >> /var/log/app.log 2>&1
0 3 * * *     /usr/bin/rsync -a /data/ /backup/data/
@reboot       /usr/local/bin/start-thing.sh
```

> cron runs with a minimal environment. Use absolute paths, and redirect output (`>> log 2>&1`) or you will never see the errors.

[(Back to Top)](#table-of-contents)

---

# SSH and Remote Access

## Connecting

```bash
ssh user@server
ssh -p 2222 user@server              # non-default port
ssh -i ~/.ssh/id_ed25519 user@server # specific key
ssh -v user@server                   # verbose, for debugging
```

**Server side**
```bash
sudo systemctl status ssh
sudo systemctl restart ssh
sudo sshd -t                         # validate config before restarting
```

`/etc/ssh/sshd_config` hardening basics: `PermitRootLogin no`, `PasswordAuthentication no`, `PubkeyAuthentication yes`.

## Keys

```bash
ssh-keygen -t ed25519 -C "you@example.com"   # modern default
ssh-copy-id user@server                      # install your public key
ssh-add ~/.ssh/id_ed25519                    # load into the agent
```

**Permissions matter — ssh refuses loose keys**
```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/authorized_keys
chmod 600 ~/.ssh/config
```

**PEM keys** (some cloud providers)
```bash
chmod 400 keyname.pem
ssh -i keyname.pem ubuntu@ec2-host
```

## The SSH Config File

`~/.ssh/config` turns long host strings into short aliases:

```
Host aws
    HostName ec2-50-50-130-50.compute-1.amazonaws.com
    User ubuntu
    IdentityFile ~/.ssh/aws.pem
    ServerAliveInterval 60

Host vps
    HostName 50.50.130.50
    Port 2222
    User root
```

```bash
ssh aws
ssh vps
```

## scp and rsync

```bash
# copy down / push up
scp user@server:/path/file.txt ./file.txt
scp ./file.txt user@server:/path/file.txt
scp -r user@server:/path/dir ./dir

# rsync: resumable, efficient, the better choice for anything large
rsync -avz --progress ./dir/ user@server:/path/dir/
rsync -avz --delete ./site/ user@server:/var/www/site/
```

> Trailing slashes matter in rsync: `dir/` copies the *contents*, `dir` copies the directory itself.

[(Back to Top)](#table-of-contents)

---

# Archives and Compression

```bash
# tar (the standard)
tar -czvf archive.tar.gz <dir>/          # create gzip-compressed
tar -xzvf archive.tar.gz                 # extract
tar -xzvf archive.tar.gz -C /target      # extract elsewhere
tar -tzvf archive.tar.gz                 # list contents without extracting

# exclude / include
tar -czvf backup.tar.gz /srv --exclude='*.log' --exclude='node_modules'
tar -czvf scripts.tar.gz $(find . -name '*.sh')

# others
gzip -k file.txt                 # file.txt.gz, keep original
gunzip file.txt.gz
zstd -19 file.tar                # much faster than gzip at similar ratios
unzstd file.tar.zst
zip -r archive.zip <dir>/
unzip archive.zip -d /target
```

| Flag | Meaning |
|---|---|
| `-c` | create |
| `-x` | extract |
| `-t` | list |
| `-z` | gzip |
| `-v` | verbose |
| `-f` | file (must come last) |
| `-k` | keep the source file |

[(Back to Top)](#table-of-contents)

---

# Git

**Start and connect a repository**
```bash
git init
git remote add origin git@github.com:username/repo.git
git add .
git commit -m "Initial commit"
git push -u origin main
```

**Everyday loop**
```bash
git status
git add <file>
git add -p                       # stage hunks interactively
git commit -m "message"
git pull --rebase
git push
```

**Branches**
```bash
git switch -c feature            # create and switch
git switch main                  # switch
git branch -a                    # list local and remote
git branch -d feature            # delete merged branch
git push origin --delete feature
```

**Undo**
```bash
git restore <file>               # discard working-tree changes
git restore --staged <file>      # unstage
git commit --amend               # fix the last commit message/content
git reset --soft HEAD~1          # undo the commit, keep changes staged
git reset --hard HEAD            # discard everything uncommitted (destructive)
git reflog                       # recover from almost any mistake
```

**Tags**
```bash
git tag -a v1.0 -m "Release 1.0"
git push origin v1.0
git tag -d v1.0                          # local
git push origin :refs/tags/v1.0          # remote
```

**Inspect and clean**
```bash
git log --oneline --graph --decorate -20
git show <commit>
git diff                         # unstaged
git diff --staged
git blame <file>
git fetch --prune                # sync remote refs, drop deleted branches
git gc --prune=now               # shrink a bloated .git
```

**Pull one file from another branch**
```bash
git switch main
git restore --source=feature -- path/to/file.txt
```

**Ignoring files** — `.gitignore`:
```
node_modules/
*.log
.env
__pycache__/
.DS_Store
```

[(Back to Top)](#table-of-contents)

---

# Docker

If Docker is not installed, use the official convenience script or the apt repository at [docs.docker.com/engine/install/ubuntu](https://docs.docker.com/engine/install/ubuntu/). On a desktop, `sudo usermod -aG docker $USER` lets you skip `sudo` (log out and back in).

**Concepts:** an *image* is a blueprint, a *container* is a running instance, a *volume* persists data, and a *registry* stores images.

```bash
docker run hello-world                       # smoke test
docker images                                # local images
docker ps                                    # running containers
docker ps -a                                 # including stopped
docker pull ubuntu:24.04
```

**Run**
```bash
docker run -it ubuntu:24.04 bash             # interactive shell
docker run -d --name web -p 8080:80 nginx    # detached, port mapped
docker run -d -v /srv/data:/data -e TZ=UTC alpine sleep infinity
```

**Inside a running container**
```bash
docker exec -it web bash
docker logs -f web
docker stats
```

**Stop and remove**
```bash
docker stop web
docker rm web
docker rm $(docker ps -aq -f status=exited)  # bulk remove stopped
docker rmi <image>
```

**Build**
```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["python", "app.py"]
```

```bash
docker build -t myapp:1.0 .
docker tag myapp:1.0 username/myapp:1.0
docker push username/myapp:1.0
```

**Compose** (v2 is built in — `docker compose`, not `docker-compose`)

```yaml
# compose.yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"
    volumes:
      - ./site:/usr/share/nginx/html:ro
  db:
    image: postgres:16
    environment:
      POSTGRES_PASSWORD: example
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata:
```

```bash
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down            # add -v to also drop volumes
```

**Reclaim space**
```bash
docker system df
docker system prune -af        # removes unused images, containers, networks
docker volume prune
```

[(Back to Top)](#table-of-contents)

---

# Databases

## MySQL and MariaDB

```bash
mysql -u root -p                          # prompt for password
mysql -u user -p -h host -P 3306 dbname
```

Flags: `-u` user (default root), `-p` prompt for password, `-h` host (default localhost), `-P` port (default 3306).

**Dump and restore**
```bash
mysqldump -u root -p --single-transaction dbname > dbname.sql
mysqldump -u root -p --all-databases > all.sql

mysql -u root -p dbname < dbname.sql
mysql -u root -p --force dbname < dbname.sql     # continue past errors
```

**Compressed, in one line** (note the `>` — the original of this cheat sheet was missing it)
```bash
mysqldump -u root -p --single-transaction dbname | gzip > dbname.sql.gz
mysqldump -u root -p --single-transaction dbname | zstd -19 > dbname.sql.zst

gunzip < dbname.sql.gz | mysql -u root -p dbname
```

**Inside the shell**
```sql
SHOW DATABASES;
USE dbname;
SHOW TABLES;
SOURCE /path/to/file.sql;
```

**Character sets and collation**
```sql
SELECT @@character_set_database, @@collation_database;
SHOW FULL COLUMNS FROM table_name;          -- collation per column
SHOW CREATE TABLE table_name;
```

Fix mojibake (`Weâ€™re` → `We’re`) — test before updating:
```sql
SELECT CONVERT(BINARY CONVERT('Weâ€™re here!' USING latin1) USING utf8mb4);
UPDATE table_name SET column_name = CONVERT(BINARY CONVERT(column_name USING latin1) USING utf8mb4);
```

## PostgreSQL

```bash
sudo -u postgres psql                     # local superuser shell
psql -h host -U user -d dbname

pg_dump -U user dbname > dbname.sql
pg_dump -U user -Fc dbname > dbname.dump  # custom format
psql -U user dbname < dbname.sql
pg_restore -U user -d dbname dbname.dump
```

```sql
\l            -- list databases
\c dbname     -- connect
\dt           -- list tables
\d table      -- describe table
\q            -- quit
```

[(Back to Top)](#table-of-contents)

---

# Bash and Scripting

**Environment**
```bash
echo $PATH
env                          # all variables
export NAME=value            # set for this shell and children
unset NAME
printenv NAME
```

**Add a directory to PATH** — in `~/.profile` or `~/.bashrc`:
```bash
if [ -d "$HOME/bin" ] ; then
  PATH="$HOME/bin:$PATH"
fi
```

Login shells read `~/.bash_profile`, then `~/.bash_login`, then `~/.profile`; interactive non-login shells read `~/.bashrc`. Put aliases and prompt tweaks in `~/.bashrc`.

**Script skeleton**
```bash
#!/usr/bin/env bash
set -euo pipefail            # exit on error, unset var, failed pipe
```

```bash
chmod +x script.sh
./script.sh
bash -x script.sh            # trace execution
```

**Redirection**
```bash
command > file               # stdout to file (overwrite)
command >> file              # append
command 2> errors.log        # stderr only
command > all.log 2>&1       # stdout and stderr
command &> all.log           # bash shorthand for the above
command < input.txt
```

**Exit codes and conditionals**
```bash
echo $?                      # exit status of the last command
command && echo ok           # run only on success
command || echo failed       # run only on failure
```

| Code | Meaning |
|---|---|
| `0` | success |
| `1` | general error |
| `2` | misuse of shell builtin |
| `126` | found but not executable |
| `127` | command not found |
| `130` | terminated by Ctrl+C |

**History and shortcuts**
```bash
history | tail -20
!!                           # repeat the last command
sudo !!                      # repeat it with sudo
!$                           # last argument of the previous command
Ctrl+R                       # reverse search history
Ctrl+A / Ctrl+E              # start / end of line
Ctrl+U / Ctrl+K              # delete to start / end of line
Ctrl+L                       # clear screen
```

**Shell completion** lives in `/usr/share/bash-completion/completions/` and `/etc/bash_completion.d/`:
```bash
sudo apt install --reinstall bash-completion
```

[(Back to Top)](#table-of-contents)

---

# Security and Updates

```bash
sudo apt update && sudo apt upgrade
sudo apt install unattended-upgrades
sudo dpkg-reconfigure --priority=low unattended-upgrades   # enable auto security updates
systemctl status unattended-upgrades

sudo ufw status verbose        # firewall state
sudo apt install fail2ban      # block repeated SSH failures
sudo fail2ban-client status sshd
```

**Check who can log in**
```bash
getent passwd | awk -F: '$3 >= 1000 && $3 < 65534 {print $1}'
sudo awk -F: '$3 >= 1000 && $7 !~ /(nologin|false)/ {print $1, $7}' /etc/passwd
sudo last -a | head           # recent logins
sudo lastb                    # failed logins
```

**File integrity quick checks**
```bash
sha256sum <file>
sha256sum -c checksums.txt
```

[(Back to Top)](#table-of-contents)

---

# Troubleshooting

**See what failed at boot**
```bash
systemctl --failed
journalctl -b -p err
dmesg -T | tail -50
```

**A disk is full but `du` doesn't show it** — deleted files still held open:
```bash
sudo lsof +L1 | head
sudo systemctl restart <service>
```

**Nothing listens on the port you expect**
```bash
sudo ss -tulpn | grep <port>
sudo ufw status
```

**Permission denied on a mounted drive**
```bash
findmnt /mnt/usb                 # check uid/gid options
sudo chown -R $USER:$USER /mnt/usb
```

**Stuck at a login loop** (desktop)

Switch to a TTY with `Ctrl+Alt+F3`, log in, then check:
```bash
ls -ld /tmp                              # must be drwxrwxrwt root root
ls -lta ~ | grep .Xauthority             # must belong to your user
cat ~/.xsession-errors
sudo chown $USER:$USER ~/.Xauthority
sudo dpkg-reconfigure lightdm
sudo apt install --reinstall ubuntu-desktop
```

Reboot after fixing — logging in without a reboot often masks an unfixed problem.

**APT broke the desktop environment**
```bash
sudo apt install ubuntu-desktop
sudo apt --fix-broken install
```

[(Back to Top)](#table-of-contents)

---

# Quick Reference

**Layout**
```
/            root of the filesystem
/etc         configuration files
/home        user home directories
/var         variable data (logs, databases, web roots)
/var/log     system logs
/tmp         temporary, cleared on reboot
/usr/bin     most executables
/opt         optional third-party software
/mnt, /media mount points
```

**Special device files**
```
/dev/null      discard everything written
/dev/zero      infinite zero bytes
/dev/random    random data (blocking)
/dev/urandom   random data (non-blocking)
```

**Keyboard**
| Shortcut | Action |
|---|---|
| `Ctrl+C` | interrupt |
| `Ctrl+Z` | suspend (`fg` to resume) |
| `Ctrl+D` | end of input / log out |
| `Ctrl+L` | clear screen |
| `Ctrl+R` | search history |
| `Ctrl+Alt+F3` | switch to TTY |
| `:q` / `:wq` | quit / save and quit in vim |

**Short flags worth knowing:** `-h` human readable, `-r` recursive, `-f` force/follow, `-v` verbose, `-n` numeric/line count, `-l` long/ list.

[(Back to Top)](#table-of-contents)

---

# Linux Facts

- **Linux** strictly means the kernel — the core that talks to hardware.
- A **distribution** bundles that kernel with userland tools, a package manager, and defaults.
- **Debian** is the ancestor of Ubuntu; Ubuntu is the ancestor of Linux Mint, Kubuntu, Xubuntu, Elementary OS, Pop!_OS and others.
- **Fedora** → **RHEL** → **CentOS Stream** / **Rocky** / **AlmaLinux** is the Red Hat lineage.
- **Arch** and **Gentoo** are rolling/source-based and expect more manual setup.
- Ubuntu releases an **LTS every two years** (`.04` of even years), supported for 5 years of standard updates — 24.04 LTS and 26.04 LTS are the current LTS lines.
- Package counts, not marketing, decide whether a guide is current: if a doc says `ifconfig`, `service`, or Ubuntu 16.04, treat it as historical.

[(Back to Top)](#table-of-contents)
