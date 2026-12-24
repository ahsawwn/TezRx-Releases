# Printers and cash drawer

*Settings → Hardware & FBR → Printer.*

## Which mode?

| Mode | Use for | QR code | Cash drawer |
|------|---------|---------|-------------|
| **OS Printer (raw ESC/POS)**: recommended | 58/80 mm thermal printers installed with their Windows (or CUPS) driver | Yes | Yes (RJ11 port on the printer) |
| **Direct ESC/POS** | Thermal printers on the network (`IP:9100`), a COM port, or USB with WinUSB | Yes | Yes |
| **OS Printer (standard)** | A4/laser/inkjet | Text only | **No** |

On Windows, follow [printer-windows-setup.md](printer-windows-setup.md):
it explains why raw mode avoids the WinUSB driver conflict.

Most cheap Chinese 58/80 mm printers (Xprinter, BlackCopper, Rongta, POS58,
Epson TM-T20/T82 and compatibles) speak ESC/POS.

## Connections (ESC/POS)

- **USB printer** (shows up under *Printers & scanners*): pick it in the list
  (shown as `vid:pid`). On Windows, if it is not listed, the vendor driver may
  hold the device exclusively: use OS mode, or replace the driver with
  WinUSB (Zadig).
- **USB virtual COM / serial** (shows under *Device Manager → Ports* as
  `COM3`…): pick the COM port; baud rate is usually **9600** (check the
  self-test printout: hold FEED while switching on).
- **Network (LAN)**: type `IP:9100` (e.g. `192.168.1.50:9100`). Give the
  printer a fixed IP.

Then **Print test receipt**: the text must fit the width with no wrapping in
the totals, and the QR must scan with a phone.

## Cash drawer

The drawer plugs into the printer's RJ11 port and opens on a kick command.
Turn on *Open drawer on cash sales*. It opens after the receipt prints, only
for cash sales; F10 on the POS opens it any time. If it does not open, try
**drawer pin 1** instead of 0. OS mode cannot open a drawer.

## Common issues

| Symptom | Fix |
|---------|-----|
| Nothing prints, no error | Wrong COM port/baud, or the printer is in a different mode. Print the self-test page; check the baud rate there. |
| "Access denied" / port busy | Another program (the vendor's tool, a second PharmaPOS) has the port. Close it. |
| Garbage characters | Baud rate mismatch (serial) or OS mode on a printer without a driver. |
| Text cut off at the right | Wrong paper width: set 58 or 80 to match the roll. |
| Paper doesn't feed / blank receipts | Thermal paper inserted upside down (the coated side faces the print head), or the roll is not thermal paper. |
| QR missing | Turn on *Show QR on receipt*; OS mode cannot print the QR image. |
| Drawer never opens | ESC/POS mode needed; try pin 1; check the RJ11 cable goes to the printer, not the phone line. |
| USB printer vanishes after unplugging | Re-plug into the **same** USB port, then *Detect again*. |
