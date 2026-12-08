# Folder and File Backup Program

A Python utility that creates a backup of a folder and keeps that backup synchronized at a configurable interval.

The program monitors the source folder, copying new and modified files to the backup and removing backup entries that no longer exist in the source.

## Features

- Creates an initial copy of a selected folder.
- Recursively synchronizes folders and files.
- Copies new and modified files.
- Removes files and folders deleted from the source.
- Runs continuously at a user-defined interval.
- Prints and records synchronization activity in `Log.log`.

## Requirements

- Python 3
- Windows-style paths

The program uses only Python standard-library modules:

- `asyncio`
- `hashlib`
- `logging`
- `os`
- `shutil`

## Usage

From the project directory, run:

```powershell
python backup_script.py
```

The program prompts for three values:

1. **Source folder path**: the folder to back up.
2. **Log directory**: an existing directory where `Log.log` will be created.
3. **Synchronization interval**: a whole number greater than zero, measured in minutes.

Example:

```text
Enter the Folder path:
C:\Users\YourName\Pictures\Important_Pictures

Enter the Log file path:
C:\Users\YourName\Documents

Enter the synchronization interval in MINUTES:
5
```

For a source folder such as `C:\Users\YourName\Pictures\Important_Pictures`, the initial backup is created beside the source as:

```text
C:\Users\YourName\Pictures\Important_Pictures_backup
```

## How Synchronization Works

- A new backup folder is created if it does not already exist.
- New files and folders are copied from the source.
- Existing files are compared using MD5 hashes of their first 128 KB.
- Changed files are copied from the source with metadata preserved.
- Entries deleted from the source are removed from the backup.

The synchronization process continues until the program is stopped with `Ctrl+C`.

## Logging

The program creates `Log.log` in the directory entered at startup. Each entry includes a timestamp and records actions such as:

- Created folders
- Created files
- Modified files
- Deleted folders
- Deleted files

The same messages are printed in the terminal.

## Limitations

- This script is designed for Windows paths.
- The source and backup directories should not overlap.
- Synchronization only occurs one way: source to backup.
- Stopping and restarting the program does not replace the existing backup; it updates the existing backup folder.
- The file-change check reads only the first 128 KB of each file, so it may not detect changes confined to later parts of large files.
- This is a local backup utility and is not a replacement for a verified or off-site backup system.

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE.md).
