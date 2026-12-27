# Install TezRx on Windows 10/11

TezRx was called PharmaPOS. Up to version 0.3.0 Windows still showed the old name.
Installing or updating to a newer version replaces PharmaPOS with TezRx by itself: see
[Moving from PharmaPOS](#moving-from-pharmapos).

Time: about 15 minutes per PC, including the setup wizard.

## Requirements

- Windows 10 (64-bit, 21H2 or later) or Windows 11
- 4 GB RAM, 500 MB free disk; works on low-end PCs (Celeron/i3)
- No administrator account needed for the standard installer (the MSI
  for IT departments needs one)
- Internet only for: the WebView2 runtime on old Windows 10 PCs (the
  installer fetches it once), updates, and FBR. Selling works offline.

## 1. Download

Each GitHub release has two Windows installers:

| File | Use it for |
|---|---|
| `TezRx_<version>_x64-setup.exe` | **Default: use this one.** Installs for the signed-in Windows user, needs no administrator password, and updates install silently (progress bar only, no UAC prompt). |
| `TezRx_<version>_x64_en-US.msi` | IT departments that require per-machine installs (Group Policy / Intune, `C:\Program Files`). Needs an administrator, and Windows asks for administrator permission on every update. |

Both are English only (Tauri's installers have no Urdu language) and both
use the same data folder, so a till can be moved from one to the other
without losing anything (see *Switching from the MSI* below).

## 2. Install (SmartScreen)

The installer is not code-signed, so Windows warns the first time:

1. Double-click `TezRx_<version>_x64-setup.exe`. *"Windows protected
   your PC"* appears.
2. Click **More info** → **Run anyway**. *(screenshot)*
3. Click through the installer (Next → Install → Finish). There is no UAC
   prompt.

TezRx installs to `%LOCALAPPDATA%\TezRx` (for example
`C:\Users\Counter1\AppData\Local\TezRx`). Use the Windows account
the till always signs in with: another Windows user on the same PC does not
see that install. Its data (database, backups, logs, licence) lives in
`%APPDATA%\pk.tezrx.app` and survives uninstalls and updates. Up to 0.5.1 the folder
was called `pk.pharmapos.app`; updating renames it.

If an antivirus quarantines the installer or `TezRx.exe`, restore it and
add an exclusion for `%LOCALAPPDATA%\TezRx` (MSI:
`C:\Program Files\TezRx`).

### Blocked by Smart App Control (Windows 11)

Some Windows 11 PCs have an extra protection called Smart App Control. It blocks programs
that Microsoft doesn't recognise and that have no paid code signing certificate. TezRx has
none yet, so the message says that Smart App Control or an *Application Control policy*
blocked the file, and there is no **Run anyway**. This doesn't mean a virus was found.

To see whether it is on: *Settings → Privacy & security → Windows Security → App & browser
control → Smart App Control*.

Windows can't make an exception for one program, so the choices are:

- **Use another PC** where it is off, or one with Windows 10. Nothing has to be changed there.
- **Turn it off** on that page, then run the installer again. This is the owner's decision:
  the PC loses this extra check for **every** program, not only TezRx. Microsoft Defender or
  your antivirus keeps working. On a PC that belongs to a company, ask its IT person first.

Before turning it off, make sure the installer came from
<https://github.com/ahsawwn/TezRx-Releases/releases>.

Leave it off for as long as the PC runs TezRx. If it is turned on again, Windows can stop
TezRx from opening or updating. Your data stays on the PC. Microsoft says recent Windows 11
updates let you turn it on again later without reinstalling Windows; on older ones that may
not be possible.

### MSI (IT departments)

Run the MSI as an administrator (or deploy it with
`msiexec /i TezRx_<version>_x64_en-US.msi /passive`). It installs for
all users to `C:\Program Files\TezRx`. Updates arrive the same way,
but each one asks for administrator permission.

### Switching from the MSI

If a till was installed with the MSI (as the first test installs were):

1. **Settings → Backup → Backup now.**
2. *Settings → Apps → TezRx (or PharmaPOS) → Uninstall*. The data folder and the
   licence are kept.
3. Install `TezRx_<version>_x64-setup.exe`. TezRx opens with the
   same data and licence; the wizard does not run again.

Do not keep both installed: Windows would list TezRx twice.

### Moving from PharmaPOS

The update installs TezRx, moves the desktop, Start menu and taskbar icons over, and
removes the old program. Data, licence and users stay as they are. Two things follow from
the new folder and file name:

- **Main till (hub) or phone dashboard:** Windows asks once more whether TezRx may use the
  network. Allow **Private networks**, or the other tills and phones can't connect. On a
  Windows account without administrator rights this needs the administrator password.
- **Antivirus exceptions** for the old folder must be added again for the new one.

An icon pinned to the taskbar opens TezRx but may still show the old name; unpin it and pin
it again. Shortcuts you made yourself in other folders must be made again.

## 3. First-run wizard

Open **TezRx** from the Start menu. The wizard opens:

1. **Welcome**.
2. **Pharmacy**: name, phone, address are required; NTN/STRN if registered.
   These print on every receipt and go to FBR.
3. **Printer**: pick the thermal printer (USB/COM) or a Windows printer,
   *Print test receipt*, or *Skip for now*. See
   [printer-setup.md](printer-setup.md).
4. **Terminals**: *first or only terminal* on the main counter PC;
   *another terminal* on extra tills (scan the hub's QR). See
   [multi-terminal-setup.md](multi-terminal-setup.md).
5. **Backup**: choose the USB drive (e.g. `E:\TezRx-Backups`). Leave it
   plugged in.
6. **Licence**: *Continue with 14-day trial*, or paste the key. Skipped if a
   key is already installed.
7. **Ready**: check the summary → **Complete setup**.

## 4. Windows Firewall (hub only)

On the hub PC Windows asks whether TezRx may use the network the first
time sync starts: allow **Private networks**. Other tills cannot reach the
hub otherwise. If you missed the prompt: *Windows Security → Firewall →
Allow an app* → tick TezRx (Private).

## 5. Licence

Settings → About → Licence → **Copy fingerprint**, send it, paste the key
you get back (Update licence). Each PC needs its own key.

## Uninstall

*Settings → Apps → TezRx → Uninstall* (same for both installers). Data in
`%APPDATA%\pk.tezrx.app` is kept; delete that folder only if you really
want to wipe the till (take a backup first).
