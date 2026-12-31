# Zsh: Corrupt History File Warning on Terminal Startup

**Date:** 2026-12-20
**Environment:** Kali Linux (zsh)

## The Problem

Every time a new terminal opened:
```text
zsh: corrupt history file /home/kali/.zsh_history
```

## Initial Confusion

- `cat ~/.zsh_history` → showed normal commands, no obvious corruption.
- `ls -l` → file existed, normal permissions (600).

## What I Tried

1. `head -c 200 ~/.zsh_history | xxd` → start looked clean.
2. `tail -c 80 ~/.zsh_history | xxd` → end looked clean.
3. `LC_ALL=C grep -n '[^ -~]' ~/.zsh_history` → printed nothing (silently skipped because file had binary bytes).
4. `file ~/.zsh_history` → returned `data`, **not** `ASCII text`. That was the clue - there are non-printable bytes hiding in the file.
5. `grep -anP '[^\x09\x0A\x0D\x20-\x7E]' ~/.zsh_history` → forced text mode and pinpointed the corrupted lines.

## The Find

The terminal display showed normal lines, but `file` reported `data` - proving zsh's strict parser was choking on hidden control/non-ASCII bytes on specific lines.

## The Solution

```bash
# 1. Backup first
cp ~/.zsh_history ~/.zsh_history.fixbak

# 2. Delete the corrupted lines (85, 86, 221)
sed -i '85d;86d;221d' ~/.zsh_history

# 3. Verify
file ~/.zsh_history
# -> /home/kali/.zsh_history: ASCII text

grep -anP '[^\x09\x0A\x0D\x20-\x7E]' ~/.zsh_history
# -> (no output, clean)

# 4. Open a new terminal / exec zsh -> warning gone
// terminal should open with no zsh corruption error on top
```

## What I Learned
cat / visual inspection is not enough to detect file corruption — the invisible bytes (control chars, NULs) are what break parsers.

file <path> is a quick first check for text vs. binary data.

GNU grep skips binary-looking files unless -a is passed; -P with an explicit character-class exclusion locates the bad bytes precisely.

Fix the data instead of deleting the whole history file — preserves all other commands.

Always back up before modifying history files.
