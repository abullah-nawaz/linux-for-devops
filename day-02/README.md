# Day 02 - Linux File and Directory Management

## Practice lab

The hands-on session was run in `~/linux-lab/day02`, created with `mkdir -p` and checked with `pwd` and `ls -la`. This README records that separate practice lab in the `linux-for-devops` learning repository.

## Verified practice

These topics and command runs appear in the two Day 02 chats.

### Create and inspect files

- Created empty files with `touch`; used `touch -c missing.txt` and `touch -a time.txt`.
- Checked file types with `file *` and listings with `ls -l`.
- Confirmed that `file *` reported the practice files as empty.
- Removed `time.txt` with `rm`.

### Create directories and nested paths

- Created `logs`, `configs`, `scripts`, and `backups` with `mkdir`.
- Used `mkdir -v` to show creation messages and saw the expected error when `logs` already existed.
- Created `projects/server/logs` with `mkdir -pv`.
- Used `ls -R` to inspect nested directories.

### Copy files and directories

- Copied files with `cp`, used `cp -i` for an overwrite confirmation, and `cp -v` to display a copy.
- Copied a nested directory tree with `cp -rv projects projects-backup`; `ls -R projects-backup` confirmed the copied structure.
- The source files were empty, so these exercises verified file operations and structure, not content copying.

### Move and rename

- Renamed a file with `mv backup.log backup1`.
- Renamed a directory with `mv logs.txt logs1`; despite its name, `logs.txt` was a directory.
- Moved directories into other directories, including `mv -v scripts backups/`, then checked the destination with `ls backups`.
- Used `mv -v` to display the move result.

### Remove files and directories

- Practiced `rm`, `rm -i`, `rm -v`, and `rm -r` on lab files and copied directories.
- Removed the empty `configs` directory with `rmdir configs`.
- Confirmed that `rmdir logs1` fails when a directory is not empty; then removed that lab directory with `rm -r logs1`.

### Inspect metadata with `stat`

- Ran `stat backups` and `stat server.txt`.
- Used `stat -c '%n | %s bytes | %A | %U | %G' server.txt` for selected fields.
- The captured output identified `server.txt` as a zero-byte regular file with mode `0644`.

### Search with `find`

- Found a named file with `find . -name "server.txt"`.
- Listed regular files with `find . -type f` and directories with `find . -type d`.
- Corrected typos such as `-typef`, `fimd`, and `-ytpe`. The session also showed that a name ending in `.txt` can still be a directory.

## Commands for revision

Run these from `~/linux-lab/day02`. They are commands demonstrated in the practice record:

```bash
file *
stat -c '%n | %s bytes | %A | %U | %G' server.txt
cp -rv projects projects-backup
mv -v scripts backups/
rm -i backup1
rmdir configs
find . -name "server.txt"
find . -type f
find . -type d
```

The copy, move, and removal commands above change the lab. For a screenshot, use the read-only checks below instead.

## Day 02 scope

The chats confirm hands-on practice with file creation, directory creation, copy, move/rename, removal, metadata inspection, and basic name/type searches. The records do not show completion of the broader combined project or the planned content-reading commands `cat`, `less`, `head`, and `tail`; they are not marked complete here.

## LinkedIn Day 08 screenshot guidance

For a clean, genuine terminal screenshot, run these read-only checks in `~/linux-lab/day02`:

```bash
pwd
find . -type f
stat -c '%n | %s bytes | %A | %U | %G' server.txt
ls -R backups
```

Keep the working-directory prompt, commands, and real output visible. For a separate local commit screenshot, run `git -C ~/linux-for-devops show --stat --oneline HEAD`. The Day 02 commit will remain local until it is explicitly pushed.
