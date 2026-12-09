# level 0 - 1

## File System & Hidden Artifacts (Levels 0–1)

### Level 0 → 1: Remote Access & Reading Standard Files

#### Objective

Establish an encrypted SSH connection to the target server (`bandit.labs.overthewire.org`) on a non-standard port (`2220`) and retrieve the initial credential stored inside the user's home directory.

#### Commands Used

```bash
# Connect to the remote host on custom port 2220
ssh bandit0@bandit.labs.overthewire.org -p 2220

# List directory contents and read the target file
ls -la
cat readme
```

#### Technical Breakdown

* `ssh -p 2220`: Connects over the Secure Shell protocol using a non-default TCP port (`-p`). Standard SSH runs on port `22`, so specifying `-p` is mandatory when services are moved to alternate ports.
* `ls -la`: Lists all files in long format (`-l`), including hidden files starting with a dot (`-a`), revealing permissions, ownership, file size, and modification timestamps.
* `cat readme`: Concatenates and prints the contents of `readme` directly to standard output (`stdout`).

#### Security / SOC Takeaway

Attackers and administrators frequently move SSH services off port `22` to reduce automated internet-wide brute-force noise. During incident triage, running `ss -tulpn` verifies which non-standard ports are listening for remote administration.

### Level 1 → 2: Handling Special Filenames (Dashed Files)

#### Objective

Read the contents of a file named `-` (a single dash) located in the home directory without the shell interpreting the filename as a command-line flag.

#### Commands Used

Bash

```
# Switch to the next user level
ssh bandit1@bandit.labs.overthewire.org -p 2220

# Read a file named "-" using explicit relative path or input redirection
cat ./-
# Alternative methods:
cat < -
cat -- -
```

#### Technical Breakdown

* Why `cat -` fails: In POSIX-compliant shells, a standalone `-` argument tells utilities like `cat` to read from standard input (`stdin`) rather than a file, causing the terminal to hang waiting for keyboard input.
* `cat ./-`: Prepending the current directory relative path (`./`) forces the shell and `cat` to treat `-` strictly as a literal file path rather than an option flag.
* `cat -- -`: The double dash (`--`) signals the end of command-line options, ensuring all subsequent arguments are parsed strictly as filenames.

#### Security / SOC Takeaway

Malware and threat actors frequently use deceptive filenames—such as `-`, spaces, or leading dots—to hide payloads in `/tmp` or `/var/tmp` and break poorly written incident response scripts that lack proper path quoting or `--` option delimiters.

```
```
