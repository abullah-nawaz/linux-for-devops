
# Day 01 — Linux System Inspection

## Learning Environment
- Operating System: Ubuntu on WSL2
- Shell: Bash
- Architecture: x86_64
- CPU: Intel Core i5-8500

## 1. System Information Commands

| Command | Purpose |
|---|---|
| whoami | Displays current username |
| hostname | Displays system hostname |
| pwd | Shows current working directory |
| uname -a | Displays kernel information |
| uname -r | Displays kernel release |
| uname -m | Displays machine architecture |
| cat /etc/os-release | Displays Linux distribution information |
| echo $SHELL | Displays current shell |
| bash --version | Displays Bash version |
| lscpu | Displays CPU information |
| id | Displays user and group IDs |

## 2. System Monitoring Commands

| Command | Purpose |
|---|---|
| who -H | Displays logged-in user information |
| uptime | Shows system uptime and load average |
| free | Displays memory and swap usage |
| free -h | Displays memory in human-readable format |
| df | Displays filesystem disk usage |
| df -h | Displays disk usage in human-readable format |

## 3. Filesystem Navigation

Commands practiced:
- `cd /` — Navigate to root directory
- `cd ~` — Navigate to home directory
- `cd ..` — Move to parent directory
- `cd -` — Return to previous directory
- `pwd` — Print working directory
- `ls` — List directory contents
- `ls -la` — List all files with detailed information
- `mkdir` — Create directories

## 4. Linux Filesystem Directories

Explored:
- `/` — Root directory
- `/home` — User home directories
- `/root` — Root user's home directory
- `/etc` — System configuration files
- `/var` — Variable data and logs
- `/tmp` — Temporary files
- `/usr` — User-space programs and resources
- `/bin` — Essential user command binaries
- `/dev` — Device files
- `/proc` — Process and kernel information

## 5. Practical Lab

Created the following practice directory:

`~/linux-lab/day01`

Practiced directory creation, navigation, and absolute and relative paths.

## 6. Key Learnings

1. Understanding the difference between Linux kernel and Ubuntu distribution.
2. Understanding the role of terminal and Bash shell.
3. Identifying system hardware and kernel information.
4. Monitoring memory, swap, disk usage, and system load.
5. Understanding Linux filesystem hierarchy.
6. Navigating directories using absolute and relative paths.

## Completion Status

Day 01 completed.

Focus: Linux fundamentals, system inspection, resource monitoring, and filesystem navigation.

Next: Advanced Linux commands and administration.
