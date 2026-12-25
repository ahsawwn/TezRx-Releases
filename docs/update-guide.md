# Updates

## How it works

- TezRx checks GitHub Releases about 20 seconds after start-up and then
  every 24 hours (Settings → Advanced → Updates to turn automatic checks
  off).
- When a new version exists, owners and managers get a message with
  **Download** or **Later**. *Later* keeps a banner on the dashboard for a week.
- *Download* fetches the update and **verifies its signature** (only packages
  signed with TezRx's key install). You can hide the progress window and
  keep selling.
- When it is ready, choose **Install and restart**. TezRx closes, installs
  the update and opens again. Finish the current sale first. If you close
  TezRx before installing, download the update again.
- On Windows with the standard installer (`…-setup.exe`) the update is
  **silent**: no administrator permission (UAC) prompt and no clicks, just a
  progress bar while the new version replaces the old one in
  `%LOCALAPPDATA%\TezRx`. Tills installed with the MSI for IT departments
  update from the MSI, and Windows asks for administrator permission on each
  update.
- Your data is never touched by an update; the database is upgraded on the
  first start of the new version.

**Best practice:** update after closing the day, not in the middle of a rush.
Take a backup first (Settings → Backup → Backup now).

**Updating from 0.3.0 or older:** Windows shows TezRx instead of PharmaPOS from then on. If
other tills or phones connect to this PC, Windows asks about the network again: allow
**Private networks**. More in [Moving from PharmaPOS](install-windows.md#moving-from-pharmapos).

## Channels

*Stable* (default) gets tested releases. *Beta* gets pre-releases too. Keep
the main counter on Stable.

## If an update fails

| Message / symptom | What to do |
|-------------------|------------|
| "Couldn't reach the update server" | No internet, or GitHub unreachable. Try later; selling is unaffected. |
| "No update information is available" | Nothing has been published yet, or the custom update URL is wrong. |
| "The update failed its security check" | The download was damaged or not genuine. It was discarded. Try again later; never install it by hand. |
| Installer blocked / disappeared | Antivirus quarantined it. Restore it, add an exclusion, or download the installer (`…-setup.exe`, or the MSI for MSI tills) from the release page and install by hand. |
| Linux DEB never updates | Expected: DEB installs are manual. Use the AppImage for auto-update. |
| AppImage "permission denied" | The AppImage is in a folder the user can't write to; move it to `~/Applications`. |

## Rolling back

There is no automatic downgrade.

1. Settings → Backup → **Backup now** (if the app still starts).
2. Uninstall, then install the previous version's installer (`…-setup.exe`/MSI/AppImage) from the
   GitHub release page.
3. If the older version refuses the database ("backup is from a newer
   TezRx"), restore the last backup taken **before** the update.

Report the problem with **Settings → About → Export diagnostics**.
