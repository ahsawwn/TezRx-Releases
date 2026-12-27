# Troubleshooting

First step for anything odd: **Settings → About → Export diagnostics** and
send the zip (no customer or sale data in it).

## App won't start

| Symptom | Fix |
|---------|-----|
| Nothing happens on Windows 10 | WebView2 runtime missing and the PC was offline during install. Connect to the internet and reinstall, or install the *Microsoft Edge WebView2 Runtime*. |
| Blank white window | Graphics driver issue. Update the GPU driver; on Linux try `WEBKIT_DISABLE_DMABUF_RENDERER=1 ./TezRx.AppImage`. |
| "TezRx couldn't start" with an error | Send diagnostics. Data is safe in the data folder. |
| Starts on the licence screen | See *Licence* below. |
| Crashes after restoring a backup | The previous database is kept as `tezrx.db.pre-restore-<time>` in the data folder. To undo, restore that file in Settings → Backup. |
| "Enter your recovery code" at the start | Windows was installed again, or the disk was moved to another computer. Type the recovery code the owner wrote down. |

Data folder: Windows `%APPDATA%\pk.tezrx.app`, Linux
`~/.local/share/pk.tezrx.app`. Up to 0.5.1 it was called `pk.pharmapos.app`.

## Printer not detected

See [printer-setup.md](printer-setup.md). Quick checks: printer on and
loaded; USB in the same port; *Detect again*; on Windows check *Device
Manager → Ports* for a COM number; on Linux add the user to `lp`/`dialout`.

## Sync disconnected

| Symptom | Fix |
|---------|-----|
| Red "not synced for 24 hours" banner on a spoke | The hub is off, or its IP changed. Start the hub; check Settings → Sync shows the hub's current URL. |
| "Connection refused" | Hub firewall blocks port 4747 (after updating from 0.3.0 or older, allow TezRx again: *Windows Security → Firewall → Allow an app*), or the hub has sync switched off. |
| "Unauthorized" | Shared secret differs: re-scan the hub's setup QR on the spoke. |
| Hub PC dead | Settings → Sync → Failover → promote a spoke. |

## Licence expired

- **Amber banner "grace period"**: the shop keeps working for up to 90 days
  after expiry. Get a renewed key and paste it in Settings → About → Update
  licence.
- **Licence screen, "trial has ended" / "expired more than 90 days ago"**:
  send the fingerprint shown on that screen to get a key. Data is intact.
- **"belongs to a different computer"**: the network card or system disk was
  replaced (or the database came from another PC). Send the new fingerprint
  for a new key.

## Backup failing

| Symptom | Fix |
|---------|-----|
| "Last backup failed" on the dashboard | USB drive unplugged or full, or the network share is offline. Reconnect it; the next backup runs within a minute. |
| "This backup is locked" when restoring | It was made on another computer. Enter that computer's recovery code in the restore window. |
| "No backup configured" | Settings → Backup → set a folder (USB drive). |
| Red "no successful backup for 24 hours" banner | Same as above; fix it today. |
| Drive letter changed (E: → F:) | Update the folder in Settings → Backup, or assign the drive a fixed letter in *Disk Management*. |
