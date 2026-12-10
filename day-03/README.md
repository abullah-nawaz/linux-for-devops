# Day 03 - Advanced find & File Content Viewing

Practical Linux file system filtering and content inspection commands used in server administration, log analysis, and DevOps workflows.

## Environment

| Component | Details |
|-----------|---------|
| Operating System | Windows 11 |
| Linux Environment | WSL2 (Ubuntu) |
| Shell | Bash |
| Workflow Tools | VS Code, Git, SSH |

## Commands Mastered

### Advanced `find` Filtering

| Command | Purpose |
|---------|---------|
| `find [path] -empty` | Locate empty files and directories |
| `find [path] -type f -empty` | Locate empty files only |
| `find [path] -type d -empty` | Locate empty directories only |
| `find [path] -size +1M` | Find files larger than the specified size threshold |
| `find [path] -size -1M` | Find files smaller than the specified size threshold |
| `find [path] -name "*.log"` | Match file names using a case-sensitive pattern |
| `find [path] -iname "*.log"` | Match file names using a case-insensitive pattern |
| `find [path] -name "*.log" -o -name "*.txt"` | Match files using logical OR across patterns |
| `find [path] -type f \( -name "*.log" -o -name "*.txt" \)` | Group OR conditions with file-type filtering |

**Key behaviors practiced:**
- Multiple tests combine with logical AND by default unless `-o` is used.
- `find -size` rounds file sizes upward to units, so `-size -1M` matches only empty (`0`-byte) files.
- `find` searches recursively across subdirectories by default.
- Glob patterns should be quoted (such as `"*.log"`) to prevent unintended shell expansion.
- Parentheses group conditions cleanly when combining `-type` with `-o`.

### File Content Viewing & Metrics

| Command | Purpose |
|---------|---------|
| `cat file` | Print full contents of small files |
| `cat -n file` | Number every output line |
| `cat -b file` | Number non-empty lines only |
| `cat -A file` | Display hidden characters such as line endings and tabs |
| `cat -s file` | Squeeze consecutive blank lines into a single blank line |
| `less file` | Interactively inspect large files without loading everything at once |
| `less -N file` | Open interactive viewer with line numbers enabled |
| `less +F file` | Follow live updates in interactive mode |
| `head -n 5 file` | Display the first 5 lines |
| `head -n -5 file` | Display all lines except the last 5 lines |
| `tail -n 5 file` | Display the last 5 lines |
| `tail -n +190 file` | Display content starting from line 190 to the end |
| `tail -F file` | Follow file updates across log rotation |
| `wc -l file` | Count lines |
| `wc -w file` | Count words |
| `wc -c file` | Count bytes |
| `wc -m file` | Count characters |
| `wc -L file` | Show maximum line length |

**Key behaviors practiced:**
- Use `less` or targeted slices (`head`/`tail`) instead of dumping huge logs with `cat`.
- Prefer `tail -F` over `tail -f` in production log monitoring so tracking continues after log rotation.
- Use `grep "pattern" file` directly instead of piping `cat file | grep "pattern"`.
- Distinguish byte count (`wc -c`) from character count (`wc -m`) when working with text encodings.

## Real-World DevOps Use Cases

| Scenario | Command |
|----------|---------|
| Locate large log files for disk cleanup | `find /var/log -type f -name "*.log" -size +100M` |
| Find empty directories in a workspace | `find /srv -type d -empty` |
| Locate configuration files by extension | `find /etc -type f -name "*.conf"` |
| Monitor live application logs safely | `tail -F /var/log/app/error.log` |
| Inspect the start of a log or data file | `head -n 20 app.log` |
| Count matching entries in recent lines | `tail -n 1000 app.log \| grep -c "ERROR"` |

## Skills Demonstrated

- Filtering filesystems with `find` by type, size, name patterns, and logical operators
- Inspecting files safely and efficiently with `cat`, `less`, `head`, `tail`, and `wc`
- Applying production-safe log viewing habits such as `tail -F` and avoiding unnecessary `cat` pipelines
