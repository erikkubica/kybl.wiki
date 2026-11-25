# Connecting your storage

Click **New connection** at the bottom of the sidebar (or use the ⌘K / Ctrl+K command palette), pick
a kind, fill in the form, then **Test connection** and **Save**. Test connection really connects
and opens the start folder, so any error it shows is the real problem.

Passwords and keys go into Kybl's encrypted store on your device, never into a settings file. See [[FAQ]].

## S3 and S3-compatible storage

Pick a provider tile. It fills in the region, endpoint and addressing style:

| Provider | Endpoint | Default region | Notes |
| --- | --- | --- | --- |
| Hetzner Object Storage | `https://<region>.your-objectstorage.com` | `nbg1` (also `fsn1`, `hel1`) | Hetzner keys can't list buckets: type your bucket name in **Bucket** |
| Amazon S3 | `https://s3.<region>.amazonaws.com` | `eu-central-1` | The endpoint can stay empty |
| Cloudflare R2 | `https://<account-id>.r2.cloudflarestorage.com` | `auto` | Replace `<account-id>` with yours |
| Backblaze B2 | `https://s3.<region>.backblazeb2.com` | `eu-central-003` | |
| Wasabi | `https://s3.<region>.wasabisys.com` | `eu-central-1` | |
| DigitalOcean Spaces | `https://<region>.digitaloceanspaces.com` | `fra1` | |
| Other (MinIO, Ceph…) | type it yourself | `us-east-1` | Path-style addressing is on |

Then the **Access key ID** and **Secret access key**. Optional:

- **Bucket**: opens straight into it. Needed when your key can't list buckets. Without it, the
  pane offers **Open bucket by name**.
- **Use path-style addressing**: needed by MinIO and many self-hosted servers.

No bucket of your own? **Kybl Storage** gives 10 GB free in the EU with no keys to type: choose
**Connect Kybl Storage** and approve the device in your browser.

## Azure Blob Storage

**Storage account**, **Container** (one per connection) and either the **Account key** or a
**SAS token**. Leave **Endpoint** empty unless you use Azurite or a national cloud.

## Google Cloud Storage

**Bucket**, plus the **service account key** (the JSON file from Google Cloud): paste it or
**Choose file…**. The endpoint is only for emulators.

## Google Drive, OneDrive and Dropbox

Click **Sign in with Google** (or Microsoft, or Dropbox), allow Kybl in the browser, and the
connection saves itself.

- **Google Drive** shows My Drive, each shared drive and Shared with me. Docs, Sheets and Slides
  download as Office files or PDF.
- **OneDrive** shows your OneDrive and a read-only Shared with me.
- Deleting goes to that service's trash, so you can restore it there.
- If access ends (password changed, access revoked), right-click the connection → **Sign in again**.
  Favorites, synced folders and jobs stay attached.

## WebDAV (Nextcloud, ownCloud, Synology…)

**Server address**, plus a user name and password if needed.

- Nextcloud / ownCloud: the server address is enough; Kybl finds your files folder. With two-step
  sign-in, use an app password.
- Synology: include the WebDAV port, e.g. `https://nas.local:5006`.
- Prefer `https://`: with `http://` your password travels unencrypted.

## SFTP and SSH

**Server**, **User name** and **Port** (empty means 22). Pasting `sftp://me@host:2222` fills in
everything. Sign in with:

- **Password** (also answers keyboard-interactive prompts)
- **Key**: OpenSSH, PEM or PuTTY `.ppk` (Ed25519, ECDSA, RSA), with its passphrase if any
- **SSH agent**: ssh-agent, Pageant, Windows' OpenSSH agent, 1Password… Nothing is stored in Kybl.

The first connection asks **Trust this server?** with its fingerprint. If the key changes later,
Kybl stops and warns you. SFTP connections also get a terminal on the server, SSH tunnels,
permissions, symbolic links and search inside files.

## FTP and FTPS

**Server** (`host:port` works) and **Encryption**:

| Choice | Port | When |
| --- | --- | --- |
| FTPS, explicit TLS | 21 | The usual choice, and the default |
| FTPS if available | 21 | Asks once before sending a password unencrypted |
| FTPS, implicit TLS | 990 | Older servers |
| None (plain FTP) | 21 | Password and files travel readable; Kybl warns you |

Leave **User name** empty to sign in anonymously. Kybl never silently drops encryption for a
server that used it before.

## Self-signed certificates

If an FTPS or WebDAV server uses its own certificate, the error offers **Trust this certificate…**
with its details and fingerprint. Trust it only if you expect it.

## Importing from FileZilla or SSH config

**Import connections…** in the New connection picker (or Settings → Connections) reads FileZilla's
Site Manager and its exports, and `~/.ssh/config`. Saved passwords and key files go into Kybl's
store, FileZilla folders become sidebar groups, and SSH `LocalForward` lines become tunnels.
`ProxyJump`/`ProxyCommand` aren't supported, and passwords behind a FileZilla master password must
be entered by hand.

More in the manual: [Connections](https://kybl.app/manual/#connections).
