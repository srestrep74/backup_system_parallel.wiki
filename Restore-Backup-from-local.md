# Restore Backup from Local File
If your backup file is stored locally, you can restore it.

## Usage
```
python -m src.main restore local --file-path path/to/backup_file.zip --output-dir path/to/restore/folder --password yourPassword123
```

### Parameters:

- --file-path: Path to the .zip file stored locally

- --output-dir: Directory where the files will be extracted

- --password: (Optional) Password used to encrypt the file

## How It Works
- The backup archive is read from disk.

- If the file is encrypted, it is decrypted using the provided password.

- The contents are extracted to the specified output directory.


This is useful when restoring from backups stored on an external drive, USB, or another local device.