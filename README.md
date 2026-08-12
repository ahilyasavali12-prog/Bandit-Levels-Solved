# OverTheWire: Bandit Wargame — Levels 0–11 Writeup

Personal notes and solutions for the first 12 levels of the [Bandit wargame](https://overthewire.org/wargames/bandit/) on OverTheWire.

> ⚠️ **Spoiler warning:** This repo contains passwords/solutions for wargame levels. OverTheWire's rules ask players not to publish spoilers publicly — keep this repo private if you plan to follow their guidelines.

## Connecting

```bash
ssh banditN@bandit.labs.overthewire.org -p 2220
```

Replace `N` with the level number. Accept the host key fingerprint on first connect (`yes`).

## Summary Table

| Level | Concept / Technique | Command(s) Used | Password Found |
|-------|---------------------|------------------|-----------------|
| 0 → 1 | Reading a plain file | `cat readme` | `6y2kwnwK6grgvwvpvLaa2T1cpFEKOhNR` |
| 1 → 2 | Filename is a literal `-` | `cat < -` | `PK8fYLZg2hnHSz83plBL1iEPKdD3QToB` |
| 2 → 3 | Filename with spaces / leading dashes | `cat "./--spaces in this filename--"` | `7ZZ2LFrykP2zEyvBl4m3clcL7tGYJPME` |
| 3 → 4 | Hidden (dotfile) | `ls -la` then `cat ...Hiding-From-You` | `xzTXq1rDJQVVAzdv5cHq1TQytTWufAMq` |
| 4 → 5 | Finding the one human-readable file among many | `cat ./-file07` (or `file ./-file*`) | `6C7h9GD8M6ai5nr7wo1RonrzFjj9yIrG` |
| 5 → 6 | `find` filtered by size + permissions | `find inhere/ -type f -size 1033c ! -executable` | `pXa26xhMWaC2SvDotA4r9EgZkulOeSBW` |
| 6 → 7 | `find` across whole filesystem, by owner/group/size | `find / -user bandit7 -group bandit6 -size 33c 2>/dev/null` | `Bmnnvf82KzQlfxgAI2d1zYbr1u9pr3E3` |
| 7 → 8 | `grep` for a keyword in a large file | `grep 'millionth' data.txt` | `VR1ljMayciFxbnUokuQmJFw6QC9VKtub` |
| 8 → 9 | Finding the one unique (non-duplicate) line | `sort data.txt \| uniq -u` | `EjmOSvuAu7sGAHqHVcBDPirRe9T03kxl` |
| 9 → 10 | Extracting text from a binary file | `strings data.txt \| grep "=="` | `B0s2khmbT9u0geKuOoVGW3JZKhndE3BG` |
| 10 → 11 | Base64 decoding | `base64 -d data.txt` | `pYfOY6HwUsDj5rL9UvyhU7MCmv8vN5Ro` |
| 11 → 12 | ROT13 decoding | `cat data.txt \| tr 'A-Za-z' 'N-ZA-Mn-za-m'` | `GROozWPO8QyN0mGrjUkID0WCYkZiQxrN` |

## Level-by-Level Details

### Level 0 → 1
Home directory contains a single `readme` file with the password in plain text.
```bash
cat readme
```

### Level 1 → 2
`ls` shows a file literally named `-`. Standard `cat -` reads from stdin instead of the file, so redirect stdin from it explicitly:
```bash
cat < -
```

### Level 2 → 3
File name: `--spaces in this filename--`. Quoting alone fails because a leading `--` is parsed as the end-of-options marker / an unknown flag. Prefix with `./`:
```bash
cat "./--spaces in this filename--"
```

### Level 3 → 4
`ls` on `inhere/` shows nothing — the file is a dotfile. Use `ls -la` to reveal it:
```bash
ls -la
cat ...Hiding-From-You
```

### Level 4 → 5
Ten files (`-file00`–`-file09`) in `inhere/`, only one is human-readable ASCII. Check each, or filter with `file`:
```bash
file ./-file*
cat ./-file07
```

### Level 5 → 6
Password file is nested inside many decoy directories under `inhere/`. It's identified by: type=file, size=1033 bytes, not executable:
```bash
find inhere/ -type f -size 1033c ! -executable
cat inhere/maybehere07/.file2
```

### Level 6 → 7
Password file lives outside the home directory, owned by `bandit7:bandit6`, exactly 33 bytes. Search the whole filesystem, discarding permission errors:
```bash
find / -user bandit7 -group bandit6 -size 33c 2>/dev/null
cat /var/lib/dpkg/info/bandit7.password
```

### Level 7 → 8
Large `data.txt`; password sits next to the keyword `millionth`:
```bash
grep 'millionth' data.txt
```

### Level 8 → 9
`data.txt` has many duplicate lines and exactly one unique line — the password. Sort first (uniq requires adjacent duplicates), then filter for uniques:
```bash
sort data.txt | uniq -u
```

### Level 9 → 10
`data.txt` is mostly binary. Extract printable strings and filter for the marker (`==`) preceding the password:
```bash
strings data.txt | grep "=="
```

### Level 10 → 11
`data.txt` is base64-encoded:
```bash
base64 -d data.txt
```

### Level 11 → 12
`data.txt` is ROT13-encoded. `tr` maps the rotated alphabet back to normal:
```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

## Key Takeaways

- **Quoting/escaping oddities**: filenames starting with `-`, containing spaces, or starting with `.` all need different handling (`cat <`, `./` prefix, `-la`).
- **`find`** is the workhorse for narrowing down files by size, owner, group, and permission — essential once decoys are introduced.
- **Text pipelines** (`grep`, `sort`, `uniq`, `strings`) solve most "find the odd one out" puzzles without needing a script.
- **Common encodings** to recognize on sight: base64 (`base64 -d`) and ROT13 (`tr 'A-Za-z' 'N-ZA-Mn-za-m'`).

## Resources

- [Bandit wargame homepage](https://overthewire.org/wargames/bandit/)
- [OverTheWire rules](https://overthewire.org/rules/)
