# Jcodes_LUK_CMDSHT

# 🐧 Linux / Ubuntu / Kali Linux Command Cheat Sheet

A quick-reference guide for essential Linux commands — perfect for beginners and advanced users alike.

---

## 🧭 Navigation & File System

| Command | Description |
|----------|--------------|
| `pwd` | Print working directory (shows current folder path) |
| `ls` | List files in current directory |
| `ls -l` | List files with detailed info (permissions, owner, size) |
| `ls -a` | List all files, including hidden ones |
| `cd <dir>` | Change directory |
| `cd ..` | Move up one directory |
| `cd /` | Go to root directory |
| `cd ~` | Go to home directory |
| `tree` | Display directory tree (may need to `sudo apt install tree`) |

---

## 📁 File & Directory Operations

| Command | Description |
|----------|--------------|
| `mkdir <dir>` | Create a new directory |
| `rmdir <dir>` | Remove an empty directory |
| `rm -r <dir>` | Remove a directory and its contents recursively |
| `rm <file>` | Delete a file |
| `cp <src> <dest>` | Copy files or directories |
| `cp -r <src> <dest>` | Copy directories recursively |
| `mv <src> <dest>` | Move or rename files/directories |
| `touch <file>` | Create an empty file or update timestamp |
| `cat <file>` | Show file contents |
| `less <file>` | View file with scroll (press `q` to quit) |
| `head <file>` | Show first 10 lines of a file |
| `tail <file>` | Show last 10 lines of a file |
| `tail -f <file>` | Follow updates to a log file in real-time |

---

## 🔍 Searching & Finding Files

| Command | Description |
|----------|--------------|
| `find <path> -name <filename>` | Search for a file by name |
| `locate <filename>` | Find file quickly (requires `sudo updatedb` first) |
| `grep <pattern> <file>` | Search for a keyword inside a file |
| `grep -r <pattern> <dir>` | Search recursively through directories |
| `grep -i <pattern> <file>` | Case-insensitive search |
| `grep -n <pattern> <file>` | Show line numbers with matches |

---

## 🧰 File Permissions & Ownership

| Command | Description |
|----------|--------------|
| `ls -l` | Show file permissions |
| `chmod <mode> <file>` | Change file permissions (e.g. `chmod 755 script.sh`) |
| `chmod +x <file>` | Make a file executable |
| `chown <user>:<group> <file>` | Change file owner and group |
| `sudo chown -R <user>:<group> <dir>` | Change ownership recursively |

---

## ⚙️ System Information

| Command | Description |
|----------|--------------|
| `uname -a` | Show kernel and system info |
| `hostname` | Display hostname |
| `hostnamectl` | Show or set system hostname |
| `lsb_release -a` | Show distribution info |
| `df -h` | Show disk usage in human-readable format |
| `du -sh <dir>` | Show total size of directory |
| `free -h` | Show memory (RAM) usage |
| `top` | Display real-time system processes |
| `htop` | Better version of `top` (install: `sudo apt install htop`) |
| `uptime` | Show how long the system has been running |
| `whoami` | Display current logged-in user |
| `id` | Show user ID and group info |

---

## 🔑 User Management

| Command | Description |
|----------|--------------|
| `sudo adduser <username>` | Create a new user |
| `sudo deluser <username>` | Delete a user |
| `sudo passwd <username>` | Change a user’s password |
| `su <username>` | Switch to another user account |
| `sudo su` | Switch to root user |
| `groups <username>` | Show which groups a user belongs to |
| `who` | Show who is logged in |
| `last` | Show login history |

---

## 🧠 Process Management

| Command | Description |
|----------|--------------|
| `ps` | Show current processes |
| `ps aux` | Show all processes with details |
| `top` | Interactive process viewer |
| `kill <PID>` | Kill process by PID |
| `kill -9 <PID>` | Force kill process |
| `pkill <name>` | Kill processes by name |
| `jobs` | List background jobs |
| `fg` | Bring a job to foreground |
| `bg` | Run a job in the background |
| `Ctrl + C` | Stop current process |
| `Ctrl + Z` | Suspend current process |

---

## 🌐 Networking

| Command | Description |
|----------|--------------|
| `ip a` | Show network interfaces and IP addresses |
| `ifconfig` | Show network info (older command) |
| `ping <host>` | Test network connection |
| `curl <url>` | Fetch a web page or data |
| `wget <url>` | Download files from the internet |
| `netstat -tuln` | Show open ports and connections |
| `ss -tuln` | Show sockets (modern replacement for netstat) |
| `traceroute <host>` | Show route packets take |
| `dig <domain>` | DNS lookup |
| `nslookup <domain>` | DNS query (older) |
| `nmap <target>` | Network scanner (install: `sudo apt install nmap`) |

---

## 📦 Package Management (APT)

| Command | Description |
|----------|--------------|
| `sudo apt update` | Update package lists |
| `sudo apt upgrade` | Upgrade all upgradable packages |
| `sudo apt install <package>` | Install a package |
| `sudo apt remove <package>` | Remove a package |
| `sudo apt purge <package>` | Remove package and config files |
| `sudo apt autoremove` | Remove unused dependencies |
| `apt search <package>` | Search for a package |
| `dpkg -l` | List installed packages |
| `dpkg -i <file.deb>` | Install from .deb file manually |

---

## 🧱 Compression & Archives

| Command | Description |
|----------|--------------|
| `tar -czf archive.tar.gz <folder>` | Create tar.gz archive |
| `tar -xzf archive.tar.gz` | Extract tar.gz archive |
| `zip -r archive.zip <folder>` | Create ZIP file |
| `unzip archive.zip` | Extract ZIP file |
| `gzip <file>` | Compress file |
| `gunzip <file.gz>` | Decompress file |

---

## 🔒 Security & Privilege

| Command | Description |
|----------|--------------|
| `sudo <command>` | Run a command as root |
| `sudo -i` | Start root shell |
| `sudo visudo` | Edit sudoers file safely |
| `history` | Show command history |
| `clear` | Clear terminal screen |
| `passwd` | Change your password |
| `chmod 600 <file>` | Secure a file (read/write only by owner) |

---

## 💾 Disk & Storage

| Command | Description |
|----------|--------------|
| `lsblk` | List block devices (disks, USBs) |
| `blkid` | Show device UUIDs |
| `mount <device> <mountpoint>` | Mount device |
| `umount <device>` | Unmount device |
| `fdisk -l` | List disk partitions |
| `df -h` | Show disk usage |
| `du -h <dir>` | Show space used by directory |

---

## 🧩 Miscellaneous Useful Commands

| Command | Description |
|----------|--------------|
| `echo "text"` | Print text to terminal |
| `date` | Show current date and time |
| `cal` | Display calendar |
| `man <command>` | Show manual for a command |
| `history` | Show previous commands |
| `alias ll='ls -l'` | Create command shortcut |
| `uptime` | Show system uptime |
| `reboot` | Restart system |
| `shutdown now` | Shut down immediately |
| `shutdown -r now` | Reboot immediately |
| `exit` | Close terminal or log out |

---

## 🧪 Kali Linux Specific Tools

| Command | Description |
|----------|--------------|
| `sudo apt install metasploit-framework` | Install Metasploit |
| `msfconsole` | Start Metasploit console |
| `nmap <target>` | Network mapping & scanning |
| `hydra -l <user> -P <wordlist> <target> <protocol>` | Brute force login |
| `airmon-ng` | Manage Wi-Fi monitor mode |
| `aircrack-ng <file.cap>` | Crack captured Wi-Fi passwords |
| `hashcat -m <mode> -a 0 <hashfile> <wordlist>` | GPU-based password cracking |
| `john <file>` | Crack passwords with John the Ripper |
| `whois <domain>` | Get domain information |

---

## 🧩 Shortcuts & Tips

| Shortcut | Action |
|-----------|---------|
| `Ctrl + C` | Stop current command |
| `Ctrl + Z` | Suspend process |
| `Ctrl + D` | Logout or end input |
| `Ctrl + L` | Clear terminal |
| `!!` | Repeat last command |
| `!<number>` | Run command from history |
| `Tab` | Auto-complete command or file name |

---

### 🧾 Pro Tip
To search your command history:
```bash
Ctrl + R
# Then type part of the command
