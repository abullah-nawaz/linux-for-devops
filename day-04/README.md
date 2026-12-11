# Day 04 - Linux Text Processing & Log Analysis

A practical deep-dive into the Linux commands used daily for searching, filtering, redirecting, and analyzing text-based data and application logs.

## Environment

| Item | Value |
|------|-------|
| OS | Windows 11 |
| Linux | WSL2 (Ubuntu) |
| Shell | Bash |
| Tools | VS Code, Git, SSH |

## Commands Mastered

### 1. Pattern Searching - grep

| Command | Purpose |
|---------|---------|
| `grep "ERROR" file.log` | Search for exact pattern (case-sensitive) |
| `grep -i "error" file.log` | Case-insensitive search |
| `grep -v "INFO" file.log` | Invert match (exclude lines containing INFO) |
| `grep -c "ERROR" file.log` | Count matching lines |
| `grep -n "ERROR" file.log` | Show line numbers with matches |
| `grep -r "ERROR" /var/log/` | Recursive search inside a directory |

### 2. Pipes and Redirection

| Operator | Purpose |
|----------|---------|
| `command1 \| command2` | Pipe: sends output of command1 to command2 |
| `command > file.txt` | Overwrite: redirect output to a file |
| `command >> file.txt` | Append: add output to the end of a file |

### 3. Text Processing - cut, sort, uniq

| Command | Purpose |
|---------|---------|
| `cut -d ' ' -f 3 file.txt` | Extract the 3rd field using space as delimiter |
| `sort file.txt` | Sort lines alphabetically |
| `sort -r file.txt` | Reverse sort |
| `sort -n file.txt` | Numeric sort |
| `uniq -c` | Count consecutive duplicate lines (usually piped after `sort`) |

## Real-World Applications

| Scenario | Command |
|----------|---------|
| **Count exact errors in a log file** | `grep -c "ERROR" app.log` |
| **Filter only critical logs** | `grep -v "INFO" app.log \| tail -n 20` |
| **Live monitor errors** | `tail -F app.log \| grep "ERROR"` |
| **Extract unique log levels and count them** | `cut -d ' ' -f 3 app.log \| sort \| uniq -c` |
| **Save filtered logs for later** | `grep "ERROR" app.log > errors_only.log` |

## Skills Demonstrated

- Efficient pattern matching and filtering using `grep`.
- Combining multiple commands using pipes (`|`) for complex log analysis.
- Redirecting command output to files (`>`, `>>`).
- Extracting columns and aggregating data using `cut`, `sort`, and `uniq`.
- Developing the troubleshooting mindset required to analyze high-volume log files.

## Common Pitfalls & Troubleshooting

| Error | Cause | Correct Approach |
|-------|-------|------------------|
| `grep: name-test: Is a directory` | `grep` defaults to files only | Use `-r` for recursive search: `grep -r "ERROR" name-test` |
| `wc -n` / `wc -v` | `wc` doesn't support these flags | Use only `-l`, `-w`, `-c`, `-m`, `-L` |
| `cut: invalid usage` | Missing `-f` flag or wrong syntax | `cut -d ' ' -f 3 file.txt` |
| `sort: cannot read: ERROR` | `sort` expects a file, not a search string | `grep "ERROR" file.txt \| sort -r` |
| `uniq -c` prints `1` for everything | Running `uniq` on raw logs without identical lines | Extract the repeating column first: `cut ... \| sort \| uniq -c` |