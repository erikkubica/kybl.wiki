# What works where

Browsing, uploading, downloading, deleting, copying between connections, previews, archives, search by name, folder sync, mirror and copy jobs work with **every** connection. The rest depends on what the service can do.

| Feature | S3 and Kybl Storage | Azure Blob | Google Cloud Storage | Google Drive | OneDrive | Dropbox | WebDAV | SFTP | FTP / FTPS | This computer |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Signs in with** | Access key | Account key or SAS | Service account | Browser | Browser | Browser | Password | Password, key or agent | Password or anonymous | Nothing |
| **Quick rename and move** | Copies | Copies | Copies | Yes | Yes | Yes | Yes | Yes | Yes | Yes |
| **Copy inside without downloading** | Yes | Same container | Same bucket | Yes | Same drive | Yes | Yes | No | No | Yes |
| **Share links** | Yes | No | No | No | Yes | Yes | No | No | No | No |
| **Deleted files can be restored** | No | No | No | Yes | Yes | Yes | No | No | No | Yes |
| **Search inside files** | No | No | No | No | No | No | No | Yes | No | Yes |
| **Uploads resume after a restart** | Yes | No | No | Yes | Yes | Yes | No | Yes | Yes | n/a |
| **Verify by checksum** | Yes (Kybl Storage: size) | Yes | Yes | Yes | Yes | Yes | Size | If the server allows | Size | Size |
| **Tags, metadata, storage class** | Yes | No | No | No | No | No | No | No | No | No |
| **Permissions (chmod)** | No | No | No | No | No | No | No | Yes | If the server allows | No |
| **Symbolic links** | No | No | No | No | No | No | No | Yes | Shown only | Shown as files |
| **New bucket from the app** | Kybl Storage only | No | No | No | No | No | No | No | No | No |
| **Edit in your own app** | Yes | Yes | Yes | Not Google Docs | Yes | Yes | Yes | Yes | Yes | Opens in place |
| **Terminal** | No | No | No | No | No | No | No | Yes | No | Yes |
| **SSH tunnels** | No | No | No | No | No | No | No | Yes | No | n/a |
| **Custom actions** | Files, on this computer | Files, on this computer | Files, on this computer | Files, on this computer | Files, on this computer | Files, on this computer | Files, on this computer | Here or on the server | Files, on this computer | Yes |
| **Mount as a drive (macOS, Linux)** | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | n/a |
| **Sync, Keep on this device** | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | Yes | The other end |
| **Largest single file** | 5 TB | — | — | 5 TB | 250 GB | 350 GB | — | — | — | — |

## Notes

- **Share links**: on S3 only people with the link can open the file. OneDrive links over an hour and Dropbox links over 4 hours are public until they end; Dropbox needs a paid plan for those.
- **"Copies"** means renaming or moving a folder copies each file and deletes the original, because that storage has no real folders. Big ones run as a job.
- **On the phone** you can browse, preview, upload, download, share, edit text and back up photos with every connection. Terminal, tunnels, folder sync, drives, custom actions and editing in other apps are in the computer app only.

Same table in the manual: [What works where](https://kybl.app/manual/#what-works-where).
