# Linux Command Cheat Sheet

A quick reference for common Linux commands used in a Kali Linux or Ubuntu lab.

## 1. Navigation and Files

| Command | Purpose |
|---|---|
| `pwd` | Print current directory |
| `ls` | List directory contents |
| `ls -la` | Include hidden files and details |
| `cd /path` | Change directory |
| `cd ..` | Go to parent directory |
| `cd ~` | Go to home directory |
| `mkdir name` | Create directory |
| `mkdir -p a/b` | Create nested directories |
| `touch file.txt` | Create empty file |
| `cp a.txt b.txt` | Copy file |
| `cp -r dir1 dir2` | Copy directory recursively |
| `mv old new` | Move or rename |
| `rm file.txt` | Delete file |
| `rmdir folder` | Delete empty directory |
| `cat file.txt` | Print file contents |
| `less file.txt` | View file page by page |
| `head -n 10 file.txt` | Show first 10 lines |
| `tail -n 10 file.txt` | Show last 10 lines |
| `tail -f logfile` | Follow new log entries |

## 2. Search and Text Processing

| Command | Purpose |
|---|---|
| `find /path -name "*.log"` | Find files by name |
| `grep "text" file.txt` | Search text in a file |
| `grep -R "text" folder/` | Search recursively |
| `wc -l file.txt` | Count lines |
| `sort file.txt` | Sort lines |
| `uniq file.txt` | Remove adjacent duplicate lines |
| `cut -d: -f1 /etc/passwd` | Extract first colon-separated field |
| `history` | Show command history |

## 3. Permissions and Ownership

| Command | Purpose |
|---|---|
| `ls -l` | View permissions and ownership |
| `chmod 644 file` | Owner read/write; others read |
| `chmod 755 script.sh` | Owner full; others read/execute |
| `chmod u+x script.sh` | Add execute permission for owner |
| `chown user file` | Change owner |
| `sudo chown user:group file` | Change owner and group |
| `umask` | Display default permission mask |

Permission values: `r = 4`, `w = 2`, `x = 1`. Example: `755 = rwxr-xr-x`.

## 4. Users and Privileges

| Command | Purpose |
|---|---|
| `whoami` | Current username |
| `id` | User and group IDs |
| `who` | Logged-in users |
| `groups` | Current user's groups |
| `sudo command` | Run command with elevated privileges |
| `passwd` | Change your password |

## 5. Package Management (Debian/Kali/Ubuntu)

| Command | Purpose |
|---|---|
| `sudo apt update` | Refresh package indexes |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt install pkg` | Install package |
| `sudo apt remove pkg` | Remove package |
| `sudo apt purge pkg` | Remove package and system config files |
| `apt search keyword` | Search packages |
| `apt show pkg` | Show package information |
| `dpkg -l` | List installed packages |
| `sudo dpkg -i file.deb` | Install local Debian package |

## 6. System Information and Processes

| Command | Purpose |
|---|---|
| `uname -a` | Kernel/system information |
| `hostname` | Show hostname |
| `date` | Show date and time |
| `uptime` | System uptime and load |
| `free -h` | Memory usage |
| `df -h` | Filesystem disk usage |
| `du -sh folder/` | Directory size |
| `top` | Live process view |
| `ps aux` | List processes |
| `kill PID` | Send termination signal |
| `systemctl status service` | Check service status |
| `sudo systemctl start service` | Start service |
| `sudo systemctl stop service` | Stop service |

## 7. Networking

| Command | Purpose |
|---|---|
| `ip addr` | Show interfaces and IP addresses |
| `ip link` | Show network interfaces |
| `ip route` | Show routing table |
| `ping -c 4 IP` | Send four ICMP echo requests |
| `ss -tuln` | Show listening TCP/UDP sockets |
| `ss -tunap` | Show socket information (some details need root) |
| `traceroute host` | Trace route to host |
| `nslookup domain` | DNS lookup |
| `dig domain` | Detailed DNS lookup |
| `curl -I https://example.com` | Fetch HTTP response headers |
| `wget URL` | Download a file |
| `ip neigh` | Show neighbor/ARP information |

Legacy alternatives: `ifconfig` and `netstat` may be present, but `ip` and `ss` are preferred on modern Linux.

## 8. Archives and Checksums

| Command | Purpose |
|---|---|
| `tar -czf archive.tar.gz folder/` | Create compressed tar archive |
| `tar -xzf archive.tar.gz` | Extract gzip tar archive |
| `unzip file.zip` | Extract ZIP archive |
| `sha256sum file` | Calculate SHA-256 checksum |
| `md5sum file` | Calculate MD5 checksum (not for security-sensitive use) |

## 9. Useful Security-Lab Commands

| Command | Purpose |
|---|---|
| `nmap -sn <LAB_SUBNET>` | Discover hosts on an authorized lab subnet |
| `nmap -sV <LAB_TARGET_IP>` | Detect services and versions on authorized target |
| `sudo tcpdump -i <INTERFACE>` | Capture traffic on selected interface |
| `nc -lv 4444` | Listen on TCP port 4444 for a controlled lab test |
| `openssl version` | Show installed OpenSSL version |
| `openssl enc -aes-256-cbc -salt -pbkdf2 -in in.txt -out out.enc` | Encrypt a test file |
| `openssl enc -d -aes-256-cbc -pbkdf2 -in out.enc -out recovered.txt` | Decrypt a test file |

Replace placeholders such as `<LAB_TARGET_IP>` with your own lab values. Do not scan or connect to systems without authorization.

## 10. Help and Documentation

- `man command` — open the manual page.
- `command --help` — show command help.
- `apropos keyword` — search manual-page descriptions.
- `which command` — show the executable path.
- `history` — view previously entered commands.

## Safety Reminders

- Review a command before running it with `sudo`.
- Be especially careful with `rm`, recursive operations, and permission changes.
- Keep vulnerable training VMs on an isolated network.
- Do not publish credentials, private keys, tokens, or sensitive packet captures.
