# rsync-profiles User Guide

`rsync-profiles` is a lightweight bash script that gives you named sync profiles so you can mirror directories with a single command — `rsync-profiles website` — instead of typing out long `rsync` commands each time.

---

## Table of Contents

1. [Requirements](#requirements)
2. [Installation](#installation)
3. [Initial Setup](#initial-setup)
4. [Config File Format](#config-file-format)
5. [Syncing a Profile](#syncing-a-profile)
6. [Excluding Files and Folders](#excluding-files-and-folders)
7. [Syncing to a Remote Server](#syncing-to-a-remote-server)
8. [Listing Profiles](#listing-profiles)
9. [All Options](#all-options)
10. [Tips and Troubleshooting](#tips-and-troubleshooting)

---

## Requirements

- **bash** 4.0 or later (macOS ships with bash 3 — install a newer version via [Homebrew](https://brew.sh): `brew install bash`)
- **rsync** (pre-installed on macOS and most Linux distributions)

---

## Installation

Copy the script to a directory that's on your `$PATH`, then make it executable:

```bash
cp rsync-profiles /usr/local/bin/
chmod +x /usr/local/bin/rsync-profiles
```

Verify it's working:

```bash
rsync-profiles --help
```

---

## Initial Setup

Generate a starter config file with example profiles:

```bash
rsync-profiles --init
```

This creates the file at:

```
~/.config/rsync-profiles/profiles.conf
```

Open it in any text editor to define your own profiles. The `--init` command will prompt before overwriting an existing file.

> **Custom config location:** Set the `RSYNC_PROFILES_CONFIG_DIR` environment variable to use a different directory.
> ```bash
> export RSYNC_PROFILES_CONFIG_DIR=~/Dropbox/config/rsync-profiles
> ```

---

## Config File Format

The config file uses a simple INI-style format. Each **profile** starts with a `[profile-name]` header and contains key-value pairs beneath it.

```ini
# Lines starting with # are comments and are ignored

[website]
source = ~/projects/website/
target = /backups/website
exclude = .git
exclude = node_modules
exclude = *.log
exclude = .env
```

### Keys

| Key | Required | Description |
|---|---|---|
| `source` | ✅ Yes | The directory to sync **from** |
| `target` | ✅ Yes | The directory to sync **to** (local path or `user@host:/path`) |
| `exclude` | No | A file/folder pattern to skip. Repeat for multiple exclusions |
| `rsync_opts` | No | Extra `rsync` flags, space-separated (e.g. `--compress`) |

### Source path: trailing slash matters

A trailing `/` on the source path syncs the **contents** of the directory rather than the directory itself. This is almost always what you want.

```ini
# Syncs the CONTENTS of website/ into /backups/website/
source = ~/projects/website/

# Syncs the FOLDER itself, creating /backups/website/website/
source = ~/projects/website
```

---

## Syncing a Profile

```bash
rsync-profiles <profile-name>
```

**Example:**

```bash
rsync-profiles website
```

This runs rsync with the settings defined in the `[website]` profile. You'll see output like:

```
▸ Profile:  website
▸ Source:   /Users/rob/projects/website/
▸ Target:   /backups/website
▸ Excludes: .git node_modules *.log .env

▸ Running: rsync -avh --delete --exclude .git --exclude node_modules ...

sending incremental file list
src/main.py
src/utils.py

sent 4.2K bytes  received 89 bytes  8.58K bytes/sec
total size is 48.3K  speedup is 10.98

✓ Sync complete for [website]
```

### Dry run — preview changes without syncing

Pass `--dry-run` to see exactly what *would* be transferred before committing:

```bash
rsync-profiles website --dry-run
```

This is highly recommended the first time you run a new profile.

### Default rsync behaviour

The script runs rsync with `-avh --delete` by default:

| Flag | Effect |
|---|---|
| `-a` | Archive mode — preserves permissions, timestamps, symlinks |
| `-v` | Verbose output showing transferred files |
| `-h` | Human-readable file sizes |
| `--delete` | Removes files from the target that no longer exist in the source |

> ⚠️ **`--delete` is on by default.** Files deleted from the source will also be deleted from the target. Use `--dry-run` first if you're unsure.

---

## Excluding Files and Folders

Add one `exclude` line per pattern in your profile. Patterns follow standard rsync exclude rules.

```ini
[myproject]
source = ~/projects/myproject/
target = /backups/myproject
exclude = .git           # Exact directory name
exclude = node_modules   # Exact directory name
exclude = *.log          # Wildcard: any file ending in .log
exclude = .env           # Exact filename
exclude = dist/          # Trailing slash: only match directories
exclude = **/.DS_Store   # Double wildcard: match in any subdirectory
```

Common exclusions to consider:

- `.git` — version control history
- `node_modules` — JavaScript dependencies (reinstallable)
- `__pycache__`, `*.pyc` — Python bytecode
- `.env` — environment files containing secrets
- `*.log` — log files
- `dist/`, `build/` — generated output

---

## Syncing to a Remote Server

Set `target` to a remote path using standard SSH syntax:

```ini
[website]
source = ~/projects/website/
target = user@myserver.com:/var/www/website
exclude = .git
exclude = node_modules
rsync_opts = --compress
```

rsync uses SSH under the hood. For passwordless syncing, make sure your SSH key is added to the remote server's `~/.ssh/authorized_keys`.

You can also sync **from** a remote server to a local path by swapping `source` and `target`:

```ini
[pull-backups]
source = user@myserver.com:/var/backups/
target = ~/local-backups
```

---

## Listing Profiles

See all configured profiles at a glance:

```bash
rsync-profiles --list
```

Output:

```
Configured profiles:

  website        ~/projects/website/ → /backups/website  (4 exclusions)
  website              ~/projects/website/ → user@myserver.com:/var/www/website  (3 exclusions)
```

---

## All Options

```
Usage: rsync-profiles <profile-name> [options]
       rsync-profiles --list
       rsync-profiles --init

Options:
  --dry-run     Preview what would be transferred without making changes
  --verbose     Show more detailed rsync output
  --list        List all configured profiles
  --init        Create a starter config file
  -h, --help    Show help
```

---

## Tips and Troubleshooting

**Profile not found**
Make sure the profile name matches the header in your config exactly (case-sensitive). Run `rsync-profiles --list` to confirm the name.

**Always dry-run a new profile first**
Before running a sync on important data, use `--dry-run` to verify the source, target, and exclusions look correct.

**Automate with cron**
Run a profile on a schedule by adding it to your crontab (`crontab -e`):

```cron
# Sync website every day at 2am
0 2 * * * /usr/local/bin/rsync-profiles website >> ~/logs/rsync.log 2>&1
```

**Using a shared config across machines**
Store your config file in a synced folder (Dropbox, iCloud, etc.) and point the script at it:

```bash
# Add to ~/.bashrc or ~/.zshrc
export RSYNC_PROFILES_CONFIG_DIR=~/Dropbox/config/rsync-profiles
```

**rsync not found**
Install rsync via your package manager:
- macOS: `brew install rsync`
- Ubuntu/Debian: `sudo apt install rsync`
- Fedora/RHEL: `sudo dnf install rsync`
