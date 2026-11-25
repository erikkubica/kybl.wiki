# FAQ

### Is Kybl free?
Yes. The app is free and open source under the [MIT License](https://github.com/erikkubica/kybl/blob/main/LICENSE).
Kybl Storage (optional) has a free 10 GB tier.

### Does Kybl see my files or passwords?
No. Kybl talks directly to the services you connect; your files, keys and passwords don't pass
through Kybl's servers. There is no telemetry, no analytics, no tracking and no ads. The one
exception is Kybl Storage, if you choose to use it (below).

### Where are my passwords and keys kept?
In an encrypted file on your device. Only the key to that file is in your system's keychain: the
macOS Keychain, Windows Credential Manager, or the Secret Service on Linux (iOS Keychain on iPhone;
sealed by the Android Keystore on Android). So there's one keychain question at most, and never a
settings file with passwords in it. Connection details (server, user name, region) are stored
separately, without secrets.

### What is Kybl Storage?
S3 storage run by Kybl, for people without a bucket of their own. Choose **Connect Kybl Storage**,
approve the device in the browser (or with a code on another device) and the app gets its own
access key. [app.kybl.app](https://app.kybl.app/) shows usage, devices and buckets, and makes keys
for other S3 tools.

- 10 GB free, stored in the EU (Germany).
- **Encrypted at rest** with AES-256 and a separate key per bucket (SSE-C). The storage provider,
  its staff and its backups see only ciphertext. File names and sizes stay visible.
- **Not end-to-end.** Kybl's servers do the encrypting, so they see files as they pass through. For
  data only you should ever read, encrypt it before uploading.

### How do updates work?
Kybl checks GitHub Releases shortly after it starts and every 6 hours (Settings → General), and
nothing installs without asking. Each download is checked against its published SHA-256 before it
runs. macOS, Windows and the Linux AppImage update in place; `.deb`/`.rpm` and Android open the new
package; iPhone updates through AltStore or SideStore. If transfers are running or a terminal is
busy, Kybl waits before restarting.

### Why does renaming a folder on S3 take so long?
S3 has no real folders, only key prefixes. Renaming or moving a folder copies every object and then
deletes the originals. Big ones run as a job you can follow in the Activity panel. The same goes for
Azure Blob and Google Cloud Storage. See [[What works where|What-works-where]].

### Can I use Kybl like a two-pane commander?
Yes. Split the pane (⌘\ / Ctrl+\), then **Tab** switches pane and **F5**/**F6** copy or move to the
other one. See [[Keyboard shortcuts|Keyboard-shortcuts]].

### Can I mount a bucket as a drive?
On macOS and Linux, yes: any connection can be mounted. Not on Windows yet; use folder sync or
**Keep on this device** there.

### What does the phone app do?
Browse, preview, upload, download, share, edit text and back up photos, with every connection.
Transfers keep going in the background. Terminal, tunnels, folder sync, drives, custom actions and
editing in other apps are in the computer app only.

### Why is the iPhone app sideloaded?
Kybl isn't on the App Store, so the `.ipa` is unsigned and installed with AltStore, SideStore or
Sideloadly. See [[Installing]].

### Can I import my FileZilla sites?
Yes: **Import connections…** reads FileZilla's Site Manager and `~/.ssh/config`. See
[[Connecting your storage|Connecting-your-storage]].
