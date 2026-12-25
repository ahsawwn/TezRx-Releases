# Install TezRx on Windows 10/11

TezRx was called PharmaPOS before version 0.3.0. Windows still uses the old name for
the installer, the Start menu and the installed-apps list, so that updates keep
replacing the copy you already have.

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
| `PharmaPOS_<version>_x64-setup.exe` | **Default: use this one.** Installs for the signed-in Windows user, needs no administrator password, and updates install silently (progress bar only, no UAC prompt). |
| `PharmaPOS_<version>_x64_en-US.msi` | IT departments that require per-machine installs (Group Policy / Intune, `C:\Program Files`). Needs an administrator, and Windows asks for administrator permission on every update. |

Both are English only (Tauri's installers have no Urdu language) and both
use the same data folder, so a till can be moved from one to the other
without losing anything (see *Switching from the MSI* below).

## 2. Install (SmartScreen)

The installer is not code-signed, so Windows warns the first time:

1. Double-click `PharmaPOS_<version>_x64-setup.exe`. *"Windows protected
   your PC"* appears.
2. Click **More info** → **Run anyway**. *(screenshot)*
3. Click through the installer (Next → Install → Finish). There is no UAC
   prompt.

TezRx installs to `%LOCALAPPDATA%\PharmaPOS` (for example
`C:\Users\Counter1\AppData\Local\PharmaPOS`). Use the Windows account
the till always signs in with: another Windows user on the same PC does not
see that install. Its data (database, backups, logs, licence) lives in
`%APPDATA%\pk.pharmapos.app` and survives uninstalls and updates.

If an antivirus quarantines the installer or `pharma-pos.exe`, restore it and
add an exclusion for `%LOCALAPPDATA%\PharmaPOS` (MSI:
`C:\Program Files\PharmaPOS`).

### MSI (IT departments)

Run the MSI as an administrator (or deploy it with
`msiexec /i PharmaPOS_<version>_x64_en-US.msi /passive`). It installs for
all users to `C:\Program Files\PharmaPOS`. Updates arrive the same way,
but each one asks for administrator permission.

### Switching from the MSI

If a till was installed with the MSI (as the first test installs were):

1. **Settings → Backup → Backup now.**
2. *Settings → Apps → PharmaPOS → Uninstall*. The data folder and the
   licence are kept.
3. Install `PharmaPOS_<version>_x64-setup.exe`. TezRx opens with the
   same data and licence; the wizard does not run again.

Do not keep both installed: Windows would list PharmaPOS twice.

## 3. First-run wizard

Open TezRx: it is **PharmaPOS** in the Start menu. The wizard opens:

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

On the hub PC Windows asks whether PharmaPOS (TezRx) may use the network the first
time sync starts: allow **Private networks**. Other tills cannot reach the
hub otherwise. If you missed the prompt: *Windows Security → Firewall →
Allow an app* → tick PharmaPOS (Private).

## 5. Licence

Settings → About → Licence → **Copy fingerprint**, send it, paste the key
you get back (Update licence). Each PC needs its own key.

## Uninstall

*Settings → Apps → PharmaPOS → Uninstall* (same for both installers). Data in
`%APPDATA%\pk.pharmapos.app` is kept; delete that folder only if you really
want to wipe the till (take a backup first).
