# Several tills on one LAN (hub + spokes)

One PC is the **hub** (usually the main counter, or a back-office PC that is
always on). Every other till is a **spoke**. Each till sells on its own
database and keeps working when the network drops; changes sync through
the hub every few seconds when it is reachable.

```
          router / switch
       ┌────────┼─────────┐
   Hub (Counter 1)  Spoke (Counter 2)  Spoke (Counter 3)  Spoke (Counter 4)
   192.168.1.10
```

## Network

- All tills on the **same LAN** (wired is best; Wi-Fi works).
- Give the hub a **fixed address**: in the router, *DHCP reservation* for
  the hub's MAC address (preferred), or a static IP outside the DHCP range.
  If the hub's IP changes, every spoke loses it.
- The hub listens on TCP **4747** (Settings → Sync to change). Allow it in
  the hub's firewall for *Private* networks only. Do not port-forward it to
  the internet.
- Traffic is signed with a shared secret (HMAC) but not encrypted; keep it on
  the shop's LAN.

## Setup

1. **Hub first.** Install, run the wizard, choose *first (or only)
   terminal*. Note the hub URL it shows (e.g. `http://192.168.1.10:4747`).
2. On the hub: *Settings → Sync → Create setup QR code*.
3. **Each spoke.** Install, run the wizard, choose *another terminal is
   already set up*, **Scan QR** (webcam) or paste the setup code. Give each
   till its own name (Counter 2, Counter 3…).
4. Check: sell one item on Counter 2; it appears on the hub within a minute
   (and the reverse).
5. Licence each till separately (each has its own fingerprint).

## Day to day

- The hub should be switched on whenever the shop is open. Spokes keep
  selling while it's off and catch up when it returns.
- *Stock shortfalls*: two tills can sell the last unit while disconnected.
  Both sales are kept; the hub logs a **shortfall** to count and resolve
  (Settings → Sync).
- If the hub PC dies: *Settings → Sync → Failover* on a spoke promotes it to
  hub; point the other spokes at it.
- Back up **the hub** to a USB drive; spokes back up too (cheap insurance).
