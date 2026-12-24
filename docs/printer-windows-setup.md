# Thermal printer setup on Windows

*Settings → Hardware & FBR → Printer.* Four ways to connect a receipt
printer. **Path 1 is the right one for almost every pharmacy.**

| Path | Mode in PharmaPOS | QR code | Cash drawer | Printer still works in other apps | Driver |
|---|---|---|---|---|---|
| **1. Windows driver (recommended)** | OS Printer (raw ESC/POS) | Yes | Yes | **Yes** | Vendor driver |
| 2. Network (Ethernet) | Direct ESC/POS → Network | Yes | Yes | Yes | None |
| 3. USB direct | Direct ESC/POS → USB | Yes | Yes | **No** | WinUSB (replaces the vendor driver) |
| 4. COM port (serial / USB-serial) | Direct ESC/POS → Serial | Yes | Yes | Usually | COM-port driver |
| A4 / laser / inkjet | OS Printer (standard) | No (text) | No | Yes | Vendor driver |

Why this matters: Windows lets only one driver own a USB device. Direct USB
ESC/POS needs the generic **WinUSB** driver, so once WinUSB is installed
the printer disappears from *Printers & scanners* and the standard OS mode
stops working. **OS Printer (raw ESC/POS)** avoids that. It hands the
printer's own language (ESC/POS) to the Windows print spooler marked
**RAW**, so the driver passes it through untouched. You get the QR code
and the cash drawer, and the printer stays a normal Windows printer.

---

## Path 1: Windows driver + OS Printer (raw ESC/POS) (recommended)

1. **Install the printer the normal way.** Use the vendor's driver from the
   CD or the vendor's website (Xprinter, BlackCopper, Rongta, Epson TM
   series, …). Plug in USB and switch it on. It appears in *Settings →
   Bluetooth & devices → Printers & scanners*, e.g. `XP-80C`.
2. In Windows, open the printer → *Print a test page*, to confirm the driver
   works.
3. In PharmaPOS: **Settings → Hardware → Printer**
   - Mode: **OS Printer (raw ESC/POS)**
   - Printer: pick `XP-80C` from the list (↻ refreshes it). Leave it on
     *System default printer* only if the thermal printer is the Windows
     default.
   - Paper width: **80 mm** or **58 mm**
   - *Open cash drawer on cash sales*: on, if a drawer is connected
4. **Save**, then **Print test receipt**. The receipt prints with a QR
   code, and the columns fit the paper.
5. **Open drawer**: the drawer pops. The drawer cable goes into the
   printer's **RJ11** port ("DK" / "Cash drawer"), not into the PC.
   If it does not open, set *Drawer pin* to **Pin 5** and try again.

If the test receipt prints garbage (rows of random characters or symbols),
the printer does not speak ESC/POS. Use **OS Printer (standard)** instead:
plain text, no drawer.

> **First-run wizard:** new installs pre-select this mode for the printer
> step.

## Path 2: Network printer (Ethernet, port 9100)

Works the same on Windows and Linux and needs no driver at all.

1. Print the printer's self-test page (hold **FEED** while switching on). It
   shows the IP address, e.g. `192.168.1.87`.
2. Give the printer a **fixed IP**: reserve it in the router (DHCP
   reservation), or set a static IP with the vendor's network tool. A
   changing IP breaks printing after the next power cut.
3. PharmaPOS: Mode **Direct ESC/POS** → Connection **Network (TCP)** →
   Address `192.168.1.87:9100` (port 9100 is the standard "raw" port; if no
   port is given, 9100 is used).
4. Save → **Print test receipt** → **Open drawer**.

Several tills can share one network printer.

## Path 3: USB direct (WinUSB): only for a dedicated printer

Choose this only if the printer is used by PharmaPOS and nothing else, and
Path 1 is not possible (for example, no vendor driver exists).

**What it costs:** WinUSB *replaces* the vendor driver. The printer vanishes
from *Printers & scanners*: no Windows test page, no printing from Word,
Excel or a browser, and **OS Printer** modes stop working until the vendor
driver is reinstalled.

1. Download **Zadig** (zadig.akeo.ie). *Options → List All Devices* →
   pick the printer (e.g. `USB Printing Support` or `POS58`) → target driver
   **WinUSB** → *Replace Driver*.
2. PharmaPOS: Mode **Direct ESC/POS** → Connection **USB**. A warning
   explains the WinUSB trade-off and offers *Switch to raw mode*. Choose
   *Continue with USB anyway*.
3. Address: pick the detected `vid:pid` (e.g. `0416:5011`) → Save → Print
   test receipt.

To undo: *Device Manager* → the printer → *Uninstall device* (tick
"delete the driver"), unplug and replug, then reinstall the vendor driver.
After that, Path 1 works again.

## Path 4: COM port (serial, or USB that shows up as a COM port)

Some printers (and USB-to-serial cables) appear under *Device Manager →
Ports (COM & LPT)* as `USB-SERIAL CH340 (COM3)` rather than as a printer.

1. PharmaPOS: Mode **Direct ESC/POS** → Connection **Serial / COM**.
2. Click **Detect COM ports** and pick the port (e.g. `COM3`), or type it.
3. Baud rate: as printed on the self-test page; **9600** for most, 115200
   for some newer models.
4. Save → Print test receipt → Open drawer.

Only one program can open a COM port at a time. Close vendor utilities that
keep it open.

---

## Troubleshooting

| Symptom | Fix |
|---|---|
| Printer not in the list (Path 1) | Install the vendor driver; click ↻. The list is what Windows shows in *Printers & scanners*. |
| "Can't open printer …" | The name changed (printer re-installed). Pick it again from the list and save. |
| Garbage characters in raw mode | The printer/driver is not ESC/POS. Use OS Printer (standard). |
| QR missing | *Print the FBR QR code* is off, or the sale has no FBR number yet ("FBR: Pending"). A reprint after FBR answers includes the QR. |
| Drawer doesn't open | Cable in the printer's RJ11 port; try *Drawer pin* = Pin 5; the drawer opens on **cash** sales only (F10 opens it any time). Standard OS mode can't open drawers. |
| USB direct: "can't claim USB printer" | WinUSB is not installed for that device (Zadig), or another app holds it. Prefer Path 1. |
| Network: times out | Wrong IP, printer on another subnet, or the IP changed: reserve it in the router. |
| COM: "Access is denied" | Another program has the port open; close it, or reboot the PC. |

Related: [printer-setup.md](printer-setup.md).
