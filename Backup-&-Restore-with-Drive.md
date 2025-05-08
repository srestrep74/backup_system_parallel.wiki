# Google Drive Backup & Restore System
This backup system supports saving and restoring ZIP backups directly to and from Google Drive using folder and file IDs. No browser authentication is required — IDs are specified directly in the command line.

## How It Works
- Supports optional AES-256 encryption with a user-defined password.

- Backup to Drive: Uploads a ZIP archive to a specified Drive folder using its ID.

- Restore from Drive: Downloads a ZIP file from Drive using its file ID and extracts its contents.

- The system assumes pre-authenticated access (e.g., a credentials.json file is already present and authorized).

## Usage
- Backup to Google Drive

```
python -m src.main backup path/to/your/folder --output output_file.zip --password yourPassword123
```


### Parameters:

- path/to/your/folder: The folder to back up

- --output: Name for the compressed ZIP file

- --password: (Optional) Password for encryption (AES-256)

- --drive-folder-id: Google Drive folder ID where the ZIP will be uploaded

## Restore from Google Drive

```
python -m src.main restore drive --file-id your_zip_file_id --output-dir path/to/restore/folder --password yourPassword123
```


### Parameters:

- --file-id: Google Drive file ID of the .zip file to restore

- --output-dir: Directory where contents will be extracted

- --password: (Optional) Password used for encryption, if any

## Notes
- The file/folder IDs must be obtained manually from Google Drive.

- No browser window is opened; authentication is handled via stored credentials.

- Ensure your credentials.json are valid and present in the appropriate directory.