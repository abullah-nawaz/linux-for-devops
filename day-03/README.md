# Day 03 — Advanced `find` & File Content Viewing

> **Date:** 2026-12-10
> **Environment:** WSL2 (Ubuntu) on Windows 11 | Shell: Bash | User: `abdullah`
> **Repository:** [linux-for-devops](https://github.com/abullah-nawaz/linux-for-devops)

---

## 1. Learning Objectives

- Complete the pending **`find` advanced tests** from Day 02 (`-size`, `-name`, `-iname`, `-o`, parentheses).
- Understand `find` **rounding behavior** and **operator precedence**.
- Learn **file content viewing** commands: `cat`, `less`, `head`, `tail`, `wc`.
- Practice safe log inspection and professional command-line habits.
- Document errors honestly and learn from each mistake.

---

## 2. Environment

| Item | Value |
|------|-------|
| OS | Windows 11 |
| Linux Environment | WSL2 (Ubuntu) |
| Shell | Bash |
| Hostname | `DESKTOP-P0DGC1U` |
| Practice Directory | `~/linux-lab/name-test/` |
| Repository Directory | `~/linux-for-devops/` |
| Editor | VS Code |
| Git / GitHub | Configured with SSH |

---

## 3. Part A — Advanced `find` (Day 02 Pending Completion)

### 3.1 `find -empty` — Verified

| Command | Output | Meaning |
|---------|--------|---------|
| `find . -empty` | `./copy.notes.txt`, `./logs` | Empty files **and** directories |
| `find . -type f -empty` | `./copy.notes.txt` | Only empty **files** |
| `find . -type d -empty` | `./logs` | Only empty **directories** |

**Key concept:** Multiple tests in `find` combine as **AND** by default.

---

### 3.2 `find -size` — Verified

| Command | Output | Explanation |
|---------|--------|-------------|
| `find . -type f -size +1M` | `./big.txt` | Files strictly larger than 1M |
| `find . -type f -size -1M` | `./empty.txt` | Only 0-byte files (rounding gotcha) |
| `find . -type f -size 0` | `./empty.txt` | Same as `-empty` for files |
| `find . -type f -size 1M` | `./small.txt`, `./exact.txt` | 600K rounds up to 1M |
| `find -type f -size -1M` | `./day02/copy.notes.txt`, `./empty.txt` | No path = current dir; **recursive** search confirmed |

**Units:** `c` (bytes), `k` (KB), `M` (MB), `G` (GB) — case-sensitive.

**Rounding gotcha:** `find` rounds **up** each file size. `500K` → treated as `1M`. Therefore `-size -1M` matches **only empty files**.

---

### 3.3 `find -name` / `-iname` — Verified

Test files: `app.log`, `error.log`, `App.LOG`, `notes.txt`, `data1.txt`, `data2.txt`, `file1.csv`

| Command | Output | Explanation |
|---------|--------|-------------|
| `find . -name "*.log"` | `app.log`, `error.log` | **Case-sensitive** — `App.LOG` excluded |
| `find . -name "*.LOG"` | `App.LOG` | Matches uppercase only |
| `find . -iname "*.log"` | `app.log`, `error.log`, `App.LOG` | **Case-insensitive** — all three matched |
| `find . -name "*.log" -name "app*"` | `app.log` | **AND** — both conditions must be true |
| `find . -name "*.log" -o -name "*.txt"` | 2 logs + 3 txts | **OR** — any condition matches |

**Rule:** Patterns with globs must be **quoted** (`"*.log"`) — otherwise the shell expands them before `find` sees them.

---

### 3.4 `find` Precedence — Theory Only (not practically verified)

When combining `-type` with `-o`, **parentheses are required**:

```bash
# Ambiguous — -type f applies only to first condition
find . -type f -name "*.log" -o -name "*.txt"

# Correct — group applies -type f to both
find . -type f \( -name "*.log" -o -name "*.txt" \)
