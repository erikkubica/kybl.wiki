# Troubleshooting

When something fails, Kybl says why in plain words and usually offers the fix right there, often
with **Try again**. The common ones:

### "Couldn't connect" or "Can't reach the storage server"
- Check your internet connection, and your VPN if the server needs one.
- Edit the connection and check the endpoint or server address and port. "Nothing is answering at
  that address" means the address is wrong or the server is down.
- **Try again** drops the old connection first, so it really reconnects.

### "Access denied"
- The key isn't allowed to do that. Check its permissions with your provider.
- A brand-new key can take a few minutes to start working at some providers (such as Hetzner).
- If your key can't list buckets, that's not a failed connection: use **Open bucket by name**, or
  set **Bucket** in the connection.

### "Doesn't recognise the access key" or "secret key doesn't match"
Enter the keys again. Copying from a web page sometimes picks up the wrong characters (Kybl trims
spaces and line breaks for you). If the credentials expired, create fresh ones.

### "This bucket lives in another region"
Set the bucket's region in the connection and check the endpoint matches it. Picking the provider
preset again fills in the right endpoint.

### "Your computer's clock is off"
S3 servers refuse requests from a clock that's too far wrong. Turn on automatic time in your system
settings and try again.

### Certificates, host keys and plain FTP
- **Trust this certificate…**: the server uses its own certificate. Trust it only if you expect it.
- **Trust this server?** on SFTP is normal the first time. If Kybl says the server's key
  **changed**, find out why before accepting it.
- **Connect without encryption** on FTP: the server offers no encryption; your password would
  travel readable.

### "Sign in again"
Google Drive, OneDrive, Dropbox or Kybl Storage stopped letting Kybl in (password changed or access
revoked). Right-click the connection → **Sign in again**, with the same account. Synced folders and
jobs carry on.

### Keychain or keyring prompts
- **macOS**: Kybl asks the Keychain once for the key to its encrypted store. Choose **Always Allow**.
- **Linux**: if Kybl can't save secrets, install and unlock a Secret Service such as GNOME Keyring
  or KWallet.
- **Android**: removing the screen lock or restoring a backup to another phone can lose the key;
  Kybl tells you, and you enter your passwords again.

### macOS won't open it, Windows SmartScreen warns, iPhone app stopped opening
See [[Installing]]: **Open Anyway** in Privacy & Security on macOS, **More info → Run anyway** on
Windows, and refresh Kybl in AltStore or SideStore on iPhone after 7 days.

### Other messages

| Message | What to do |
| --- | --- |
| The server is busy and asked to slow down | Wait a moment, or lower **Files at the same time** in Settings → Transfers |
| The storage is full, or over its quota | Free up space or raise your plan with the provider |
| This file isn't there any more | Someone moved or deleted it. Refresh (⌘R / Ctrl+R) |
| That place is outside the folders Kybl can open here | On phones, Kybl only reaches folders you've given it |
| Drives aren't available on Windows yet | Use folder sync or **Keep on this device** instead |

## Reporting a problem

Open the **Log** tab in the Activity panel, filter to problems if you like, and click **Copy**.
Paste it into a [bug report](https://github.com/erikkubica/kybl/issues/new/choose) together with
your Kybl version (**Settings → General → About**) and system. The log never includes passwords or
what you type in a terminal, but check for bucket names or hosts you'd rather not share.

Security problems go to a [private report](https://github.com/erikkubica/kybl/security/advisories/new) instead.
