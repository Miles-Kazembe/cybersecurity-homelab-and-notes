# Linux Fundamentals — Core Commands Cheat Sheet

## 1. Navigation & Orientation
- `pwd` — Print working directory (shows the exact folder path you are currently inside).
- `ls` — List files and folders in the current directory.
- `ls -la` — List **all** files (including hidden `.` files), file sizes, owners, and permissions.
- `cd <folder>` — Change directory into `<folder>`.
- `cd ..` — Move up one folder level.
- `cd ~` — Jump straight back to your user's home directory.
- `clear` — Clear the terminal screen.

## 2. Creating, Moving & Deleting Files
- `touch <file>` — Create an empty file.
- `mkdir <folder>` — Create a new folder (`mkdir -p a/b/c` creates nested folders at once).
- `cp <source> <destination>` — Copy a file (`cp -r` copies an entire folder).
- `mv <old_name> <new_name>` — Move or rename a file or folder.
- `rm <file>` — Delete a file permanently (`rm -rf <folder>` deletes a folder and everything inside it—use carefully).

## 3. Reading & Inspecting Files
- `cat <file>` — Print the entire contents of a file to the terminal.
- `head -n 20 <file>` — Show only the first 20 lines of a file.
- `tail -n 20 <file>` — Show only the last 20 lines of a file (great for checking recent logs).
- `less <file>` — Open a long file one screen at a time (use arrow keys to scroll, press `q` to quit).
- `file <file>` — Identify the real file type (useful when an attacker disguises a script or binary).
- `strings <file>` — Extract readable plain-text words from binary or non-text files.

## 4. Searching & Filtering (Critical for CTFs & Recon)
- `grep "password" <file>` — Search for the word `"password"` inside a specific file.
- `grep -rni "password" /etc/` — Recursively (`-r`) search all files in `/etc/`, showing line numbers (`-n`), ignoring uppercase/lowercase (`-i`).
- `find / -name "flag.txt" 2>/dev/null` — Search the entire system (`/`) for `flag.txt` while hiding `Permission denied` errors (`2>/dev/null`).
- `find / -perm -4000 2>/dev/null` — Find SUID binaries (files that run with owner/root privileges—key for privilege escalation).
- `command1 | command2` — **Pipe (`|`)**: Send the output of `command1` into `command2` (e.g., `cat access.log | grep "404"`).

## 5. Users, System Info & Permissions
- `whoami` — Show which user account you are currently logged in as.
- `id` — Show your user ID (UID), group ID (GID), and all groups you belong to.
- `sudo <command>` — Run a command with root (administrator) privileges.
- `sudo -l` — List which commands your current user is allowed to run as root (always check this first after gaining access to a machine).
- `chmod +x <script.sh>` — Give a file execute (`x`) permission so you can run it (`./script.sh`).
- `chmod 755 <file>` — Set permissions to `rwxr-xr-x` (Owner: read/write/execute; Group & Others: read/execute).
- `uname -a` — Display Linux kernel version and system architecture.
- `ps aux` — List all currently running processes on the system.

## 6. Basic Networking Commands
- `ip a` (or `ifconfig`) — Show your network interfaces and IP addresses.
- `ping -c 4 <target_ip>` — Send 4 test packets to check if a target machine is reachable.
- `ss -tulnp` (or `netstat -tulnp`) — Show all open listening ports and the services running on them.
- `curl <url>` — Fetch raw web page source code or HTTP responses directly in the terminal.
- `wget <url>` — Download a file from a web server to your current folder.
- `ssh user@<target_ip>` — Connect remotely to another Linux machine over encrypted SSH.

## Part 1 Challenges & Takeaways
Finished TryHackMe's Linux Fundamentals Part 1 using the AttackBox terminal. Getting used to folder paths and reading files with `pwd`, `ls`, `cd`, and `cat` took a bit of trial and error at first, including running into a `bash: syntax error near unexpected token` newline`` message before getting comfortable with command syntax and closing the AttackBox properly to save daily free time. 
