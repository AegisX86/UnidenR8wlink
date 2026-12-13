# Uniden R8w Bluetooth protocol

How the R8w talks over BLE: characteristics, packet formats, and what
every field means. Originally worked out by decompiling the R/Tach
Android app (`com.uniden.rtach`) with JADX and capturing live traffic
from a real unit, with additional hardware-verified updates from Android
Bluetooth HCI snoop captures alongside the companion app.

Not affiliated with or endorsed by Uniden. This is a reverse engineering
writeup, not official documentation.

If you just want to read data, use the library and skip this: see
[README.md](https://github.com/AegisX86/UnidenR8wlink/blob/main/README.md).

## Disclaimer

Your mileage may vary. This was originally written using a single R8w on
a single firmware version. I only have one of these things and I am not
buying another one to test edge cases. It is entirely possible I have
missed or misinterpreted something. That said, based on testing,
everything below is accurate for the captured units.

Yours may differ in MAC address (obviously), firmware behaviour, and
possibly characteristic UUIDs, though those are probably consistent across
R8 units. Uniden uses the same R/Tach app across the R4w, R8w, and R9w
lineup, which suggests shared core GATT handling (and the decompiled
parser has an `isI9` flag in it), though R4w and R9w hardware have not
been verified directly here.

Where something below says "confirmed", it means it has been seen on
hardware in a capture. Everything else came out of the decompiled source
and is only as good as our reading of it.

Contributions welcome. If you have a different model, or a packet this
gets wrong, open an issue with the raw bytes.

The original captures come from a unit reporting firmware
`R8W/NA/NA/NA/NA/20251002/NA/NA` and software
`R8W/127/109/122/103/20251002/999/999/120`.

---

## Connection

### Address type

The detector advertises with a random static address. Mine is
`E0:00:00:00:23:D4`, and the top two bits being set is what makes it
static rather than resolvable-private. It does not change across power
cycles, so hardcoding it in a config file is safe. It is not a
manufacturer-assigned MAC, so do not go looking up the OUI.

### Advertising

The R8w advertises in exactly two situations: when it is unpaired and in
pairing mode (`MENU -> BT Pairing -> MENU`), or when it is paired and not
currently connected to anything.

An unpaired R8w sitting idle does not advertise at all. It will not appear
in a scan, in `bluetoothctl`, or in nRF Connect, and there is no
indication anywhere that this is deliberate. If you are scanning and
finding nothing, that is almost always why. Confirmed the hard way.

It also stops advertising the instant anything connects to it, including
BlueZ itself and including your phone in the background, which produces the
same empty scan for a completely different reason.

### Pairing is mandatory

The R8w requires a system-level Bluetooth pairing before it will accept
GATT operations. Without it the BLE connection establishes normally, the
service and characteristic enumeration works, and every read returns empty
or fails. Nothing tells you why.

BlueZ automatically tries to subscribe to the Service Changed
characteristic (`0x2a05`) after connecting, which requires authentication.
Unpaired, the R8w answers "Insufficient Authentication", BlueZ then
attempts to pair, the detector is not in pairing mode so it rejects that
with "Repeated attempts", and BlueZ drops the link. The btmon trace is the
only place any of this is visible.

Phone apps work because iOS and Android handle pairing transparently
during connection. BlueZ does not.

To pair: `MENU -> BT Pairing -> MENU` on the detector, then `bluetoothctl`,
`power on`, `agent on`, `default-agent`, `scan on`, `pair <address>`. Then
`disconnect <address>` so BlueZ lets go and your own code can take the
link. Pairing is persistent. The Bluetooth icon on the display means it
worked.

Two failure modes worth knowing about, both confirmed:

- **The pairing agent must outlive the pair.** `bluetoothctl pair <addr>`
  as a one-shot registers an agent, fires the request, and exits, taking
  the agent with it. BlueZ reports
  `org.bluez.Error.AuthenticationCanceled`, which reads as though the
  detector rejected you. Use an interactive session.
- **The first attempt often fails with `AuthenticationFailed`.** An
  identical immediate retry succeeds. Seen twice, months apart, on two
  separate re-pairings. No explanation.

### MTU

The longest alert packets run about 55 bytes. The default BLE ATT MTU only
carries 20 bytes of payload, so something has to negotiate upward.

BlueZ does this for us and I have never seen a truncated packet, but you
cannot easily verify it from Python. BlueZ does not expose the negotiated
MTU over D-Bus until the notify channel has been acquired, so bleak
reports the 23-byte default as a placeholder and warns about it. The
evidence that it really did negotiate up is in the packets: a 25-byte
telemetry notification arriving whole is impossible under a 23-byte MTU.
On Android clients, a 20-byte truncated alert notification can also arrive
if notifications start before MTU negotiation finishes, so parsers should
validate minimum field count before reading strength or frequency fields.

If you port this somewhere else and see packets cut off mid-field, that is
the first thing to check.

---

## Services and characteristics

Two custom services, plus the standard Device Information service.
18424398-7cbc-11e9-8f9e-2a86e4085a59    Uniden data service
1842467c-7cbc-11e9-8f9e-2a86e4085a59    Uniden command service
0000180a-0000-1000-8000-00805f9b34fb    Device information (standard)

| UUID | What | Properties |
|------|------|------------|
| `6c290d2e-1c03-aca1-ab48-a9b908bae79e` | Telemetry ("ETC data") | Read, Write w/o response, Notify |
| `6eb675ab-8bd1-1b9a-7444-621e52ec6823` | Alerts | Read, Write w/o response, Notify |
| `15005991-b131-3396-014c-664c9867b917` | POI / camera / user-mark stream | Read, Write w/o response, Notify |
| `2d86686a-53dc-25b3-0c4a-f0e10c8dee20` | Settings 1 | Read, Write w/o response, Notify |
| `5a87b4ef-3bfa-76a8-e642-92933c31434f` | Settings 2 | Read, Write w/o response, Notify |
| `2c86686a-53dc-25b3-0c4a-f0e10c8dee20` | Write command | Write w/o response |
| `5987b4ef-3bfa-76a8-e642-92933c31434f` | Command response | Read, Notify |
| `00002a26-0000-1000-8000-00805f9b34fb` | Firmware version | Read |
| `00002a28-0000-1000-8000-00805f9b34fb` | Software version | Read |

The Device Information service also carries Manufacturer Name String
(`0x2a29`) and Model Number String (`0x2a24`), which I have never bothered
reading.

Every vendor characteristic has a Characteristic User Description
descriptor (`0x2901`) attached. Those often contain a human-readable name
and might well identify the two settings characteristics outright. I have
not read them. If you do, please tell me what they say.

### Version strings

Both are slash-delimited, and neither is documented anywhere I could find:
firmware  R8W/NA/NA/NA/NA/20251002/NA/NA
software  R8W/127/109/122/103/20251002/999/999/120

The `20251002` in both is presumably a build date. The rest is anyone's
guess, and `999` looks like a placeholder.

### Notification behaviour

- **Telemetry**: notifies roughly once per second, whether anything
  changed or not.
- **Alerts**: notifies when the detection state changes. When all active
  alerts clear, it sends `0&0&0&0` (7 bytes) roughly 2.0 seconds after the
  last active alert frame, then goes quiet until the next threat.
- **POI / camera / user-mark stream**: notifies on `15005991` when
  subscribed, streaming `00 00` when GPS is unlocked and live binary TLV
  records of the nearest stored POIs when locked (re-sorting dynamically
  as you drive).
- **Settings**: do not push unsolicited notifications in normal
  operation. Read on demand.

"Changes" is looser than it sounds for alerts. Field 4 (`raw_signal`)
moves constantly on a live signal, and each move counts as a change, so a
weak steady detection produces several packets a second. Worth knowing if
you are redrawing a display on every one.

Alert packets are full snapshots, not deltas. Every packet describes the
complete current state.

---

## Telemetry ("ETC data")

`6c290d2e-1c03-aca1-ab48-a9b908bae79e`

UTF-8 text, `&` between fields, `,` inside grouped fields.
voltage & poi & gps & warning & scanCount & wifiStatus & brightnessStatus

Seven fields. My original notes described nine, with the GPS group
flattened out, and that was wrong. The authoritative order is the one in
the app's `parseETCData` switch statement, which assigns cases 0 through 6
to the fields below.

| # | Field | Format | Meaning |
|---|-------|--------|---------|
| 0 | voltage | `12.1` | Battery voltage |
| 1 | poi | `0` or `type,distance,limit` | Active POI warning |
| 2 | gps | `0` or `dir,speed,alt,status` | GPS group |
| 3 | warning | `0` | Warning flag |
| 4 | scanCount | `12` | See below, not a count |
| 5 | wifiStatus | `D` | Radar WiFi status |
| 6 | brightnessStatus | `D` | Auto brightness status |

GPS sub-fields:

| # | Field | Values |
|---|-------|--------|
| 0 | direction | `N`, `NE`, `E`, `SE`, `S`, `SW`, `W`, `NW` |
| 1 | speed | mph |
| 2 | altitude | feet |
| 3 | status | `C` = connected / locked, `D` = disconnected / lost |

Confirmed via hardware captures: the 4th GPS sub-field (`C` vs. `D`) is
**GPS lock status** (not City vs. Dark mode). It flips to `D` (`0,0,0,D`)
the instant GPS drops (for example inside a garage) and flips back to `C`
on re-lock, matching `15005991` switching between `00 00` and live binary
POI records.

Captured examples:

| Packet | Meaning |
|--------|---------|
| `12.1&0&W,0,193,C&0&12&D&D` | 12.1V, no POI, heading west, stopped, 193 ft, GPS locked |
| `12.2&0&S,0,2634,C&0&4&D&D` | parked, engine off, 2634 ft |
| `14.1&0&SW,0,203,C&0&13&D&B` | 14.1V (engine running), heading southwest |
| `11.8&SPEEDCAM,500,35&N,45,312,C&0&5&D&D` | Speed camera ahead, 35 limit, doing 45 north |

The POI distance units are unconfirmed. Feet would be my guess from the
values I have seen, but I have not measured it.

**`scanCount` is not a count.** The app's field name says it is and the
data says otherwise. Consecutive packets from a stationary detector read
4, 2, 4, 5, 4, so it goes down as often as up. Position in a sweep cycle,
maybe, or a number of segments currently active. Whatever it is, do not
treat it as monotonic.

Heading is noisy at a standstill. A parked detector flips between adjacent
compass points every few packets. That is GPS, not the protocol.

**Watch for cold GPS re-lock spikes.** On the exact second GPS transitions
from `D` to `C`, hardware captures have shown brief transient speed and
altitude spikes (such as `134 mph` followed 1 second later by `-715 ft`)
before settling. Clamping the first ~2 seconds after a `D` -> `C`
transition keeps bad readings out of session maximums.

**The R8w does not send your coordinates.** Heading, speed and altitude
only. The phone app gets position from the phone's GPS. I spent a while
convinced I was missing a characteristic. I was not. If you want position
on a Pi, that is your own GPS module.

---

## Alerts

`6eb675ab-8bd1-1b9a-7444-621e52ec6823`

UTF-8 text. Segments separated by `&`, one per simultaneous detection,
each either `0` (empty slot) or a comma-separated field list.
segment & segment & segment & segment

Every packet captured so far had four segments, and the display tracks up
to four alerts, but the app's parser does not cap the count and older
notes say five. Do not hard-code it. In multi-bogey captures, active
bogeys can dynamically swap slots as raw signal strength changes, and
fading bogeys can briefly report `0` bars before clearing.

| # | Field | Example | Meaning |
|---|-------|---------|---------|
| 0 | flag | `1` | Alert active |
| 1 | alert_id | `00` | Internal identifier |
| 2 | band | `KA` | See band table |
| 3 | strength | `3` | Display bars, 1-8 (`0` seen briefly on decay) |
| 4 | raw_signal | `33` | Finer-grained strength |
| 5 | frequency | `33.7850` | GHz, or laser gun ID |
| 6 | direction | `R` | `F` front, `S` side, `R` rear |
| 7 | mute | `1` | See mute table |
| 8 | rcv_mode | `0` | Receive mode status |

Captured examples:

| Packet | Meaning |
|--------|---------|
| `0&0&0&0` | Clear (arrives ~2.0s after last active alert) |
| `1,00,KA,3,33,33.7850,R,1&0&0&0` | Ka, 3/8, 33.785 GHz, rear |
| `1,00,KA,1,40,35.2000,F,1&0&0&0` | Ka, 1/8, 35.2 GHz, front, unmuted |
| `1,00,KA,1,31,35.2000,F,2&0&0&0` | same source, mute active (app or physical button) |
| `1,00,K,4,45,24.1500,F,1&0&0&0` | K, 4/8, 24.15 GHz, front |
| `1,00,K,3,25,24.1500,F,1&1,00,KA,6,55,35.5000,R,1&0&0` | K front and Ka rear at once |
| `1,00,LASER,8,0,5,F,1&0&0&0` | Kustom laser, max strength, front (synthetic) |

**The field names in the decompiled source lie.** `parseAlertBandData`
calls field 4 `raw_value` and field 5 `info`. Field 5 is the frequency. I
lost a good while trying to work out why my "frequency" was reading 33,
45, 67, 76, 26 and changing with signal strength. When the data does not
match the names, believe the data.

Field 4 is confirmed to vary independently of `strength`. On a steady 35.2
GHz source, `strength` sat at `1` across dozens of consecutive packets
while field 4 wandered between 26 and 41, climbing and falling with
proximity. On stronger passes in live drive captures, field 4 climbed up
to `146` at `8/8` bars. The exact units and maximum ceiling are still
unknown.

Field 1 (`alert_id`) reads `00` in every capture so far. If you need to
track an alert across packets, matching on band plus direction plus
frequency works better than trusting this field. Worth revisiting if
somebody catches it incrementing.

### Bands

| Value | Meaning |
|-------|---------|
| `K` | K band, 24.05-24.25 GHz (sub-24 GHz hits such as `23.9360` also observed) |
| `Ka` | Ka band, 33.4-36.0 GHz |
| `X` | X band, 10.5-10.55 GHz |
| `LASER` | Laser / LIDAR |
| `MRCD` | MultaRadar CD |
| `MRCT` | MultaRadar CT |
| `RT3` | Gatso RT3 |
| `RT4` | Gatso RT4 |
| `K POP` | K band POP mode |
| `Ka POP` | Ka band POP mode |

The band table in `Constant.java` writes Ka as `Ka`, real packets send
`KA`. The library upper-cases everything before comparing.

Ka frequencies come through to four decimal places (`33.7850`). RT3 and
RT4 have no frequency, and the app displays "Gatso" instead.

`K`, `KA`, `X`, and `MRCD` have all been confirmed in live hardware
captures.

### Mute status

From `getMuteStatus`, cross-checked against hardware HCI snoop captures:

| Value | Meaning | Confirmed on hardware |
|-------|---------|-----------------------|
| `1` | Not muted / active | yes |
| `2` | Manual mute (app `BTreqMUTE:1` or physical button) | yes |
| `3` | Mute memory (user-saved GPS lockout) | yes |
| `4` | Auto-mute memory (detector-learned false alert) | yes |
| `5` | Blocked mute | no |
| `6` | Quiet ride mute (speed-gated, observed on MRCD) | yes |

Field 7 is sticky per-alert state rather than an edge, so a UI can render
a mute indicator straight from it without tracking transitions. Pressing
the physical Mute button on the detector flips field 7 (`1` -> `2`, and
`2` -> `1` on unmute) on `6eb675ab` without emitting an unsolicited
`RDrptMUTE` packet on `5987b4ef`.

### Laser guns

When the band is `LASER`, field 5 carries a gun type ID instead of a
frequency. From `getBandFrequency`:

| ID | Gun | | ID | Gun |
|----|-----|-|----|-----|
| 0 | Generic Laser | | 10 | TraffiPat |
| 1 | LTI 20/20 | | 11 | Truspeed S |
| 2 | Stalker | | 12 | Stealth |
| 3 | RIEGL | | 13 | TruCam |
| 4 | Laser Ally | | 14 | XLR |
| 5 | Kustom | | 15 | DragonEye Compact |
| 6 | Atlanta | | 16 | DragonEye Full-Size |
| 7 | Laveg | | 17 | PoliScan |
| 8 | SL700 | | 18 | Traffistar s350 |
| 9 | SCS-102 | | 19 | Vitronic Poliscan |

(The decompiled switch is on `String.hashCode()`, so the cases jump from
54 to 1567 between IDs 9 and 10. That is just how single characters versus
two-character strings hash. I am not skipping anything.)

None of this has ever been tested against a real laser packet.

---

## POI / camera / user-mark stream

`15005991-b131-3396-014c-664c9867b917`

The stored cameras and user marks, and the only place the R8w hands out
actual coordinates. Binary, unlike everything else, for reasons known only
to Uniden. Confirmed on hardware: **saved Mute Memories are not streamed
here** (they surface live via `6eb675ab` field 7 instead).

It is a stream of variable-length TLV (Type-Length-Value) records, not a
fixed-width array. Read the type byte and payload length byte, verify
bounds, consume, repeat.

| Type byte | Len byte | Kind | Total record length | Confirmed on hardware |
|-----------|----------|------|---------------------|-----------------------|
| `00` | `00` | None / unlocked | 0 payload bytes (`00 00`) | yes |
| `01` | `0b` (11) | Speed camera | 13 bytes | no |
| `02` | `0a` (10) | Red light camera | 12 bytes | yes |
| `03` | `08` (8) | User mark | 10 bytes | yes |

Record layout:

| Offset | Length | Field | Format |
|--------|--------|-------|--------|
| 0 | 1 | Type | `01`, `02`, `03` |
| 1 | 1 | Payload length | `0b` (11), `0a` (10), `08` (8) |
| 2 | 4 | Latitude | Big-endian IEEE 754 float32 |
| 6 | 4 | Longitude | Big-endian IEEE 754 float32 |
| 10 | 2 | Angle / heading | Big-endian uint16 (0-359 deg), cameras (`01`, `02`) only |
| 12 | 1 | Speed limit | uint8, speed cameras (`01`) only, mph |

An unrecognised type byte or out-of-bounds length should stop the walk.
Guessing a length desyncs every record after it.

An unlocked GPS state or empty database reads back as `0000`, a single
type-`00` record. Since type `00` has length `00`, a parser that does not
treat it as a terminator will spin on it forever.

Synthetic `0x02` example (12 bytes):
`02 0a 42 16 00 00 c2 f4 80 00 00 b4` -> lat `37.5`, lon `-122.25`,
heading `180` deg.

---

## Settings

`2d86686a-53dc-25b3-0c4a-f0e10c8dee20` (settings 1)
`5a87b4ef-3bfa-76a8-e642-92933c31434f` (settings 2)

Both readable, neither documented. Settings 2 on my unit is entirely `ff`,
so either it is unused or everything in it is at some default.

Settings 1 is about 200 bytes and stable across reads. One region in it
looks decodable:
01 02 5e82 5e8c
01 02 5e66 5e6a
01 02 5e3b 5e3c
00 02 5d5c 5d5c     (x5)

Read as big-endian uint16 MHz, those pairs are 24194-24204, 24166-24170,
24123-24124, and 23900-23900 five times over. The first three sit squarely
inside the K band (24.05-24.25 GHz). 23900 is outside it and repeated, so
it looks like an empty-slot sentinel.

Best guess: eight K-band frequency lockout slots, three of them in use,
with the leading byte as enabled/disabled and the `02` as a band code.
Unverified. I have not correlated it against the detector's own lockout
menu, which is the obvious next step. If someone does that before I get to
it, please open an issue.

The `0x2901` descriptors on both characteristics may well just name them.
Nobody has looked.

---

## Write commands

`2c86686a-53dc-25b3-0c4a-f0e10c8dee20`, write without response.

Plain UTF-8/ASCII strings with **no** trailing `\r\n` line ending.
Responses and state confirmations come back on
`5987b4ef-3bfa-76a8-e642-92933c31434f` (`NOTIFY`).

Writing commands to `2d86686a` (Settings 1 under `18424398`) or sending
legacy `\r\n` / `AA 55 ...` frames on the R8w triggers `RDrespNAK` on
`5987b4ef`. Wait until GATT/CCCD/MTU setup completes before sending
commands.

Confirmed on hardware via Android HCI snoop captures:

| Command | Example | Observed response on `5987b4ef` |
|---------|---------|---------------------------------|
| `BTreqMUTE:1` | `BTreqMUTE:1` | `RDrespACK`, then `RDrptMUTE:1=1` |
| `BTreqMUTE:0` | `BTreqMUTE:0` | `RDrespACK`, then `RDrptMUTE:0=1` |
| `BTreqMMEM:1,<freqMhzInt>` | `BTreqMMEM:1,24115` | `RDrespACK`, then `RDrptMMEM:1=0,24115` |

Note that `BTreqMMEM:1` requires the target frequency encoded as integer
MHz (for example `24.1150 GHz` -> `24115`), rather than bare
`BTreqMMEM:1`. After `RDrptMMEM:1=0,24115`, the active alert cleared with
`0&0&0&0` roughly 0.94 seconds later.

Other `BTreq` commands from `Constant.java` / app connect captures (not
yet exercised end-to-end on hardware):

| Command | Description |
|---------|-------------|
| `BTreqMMEM:0` | Delete from mute memory |
| `BTreqUMRK:1` | Add user mark at current location |
| `BTreqUMRK:0` | Delete user mark |
| `BTreqRLCD:0` | Delete red light camera |
| `BTreqGURL:` | Sent on R/Tach connect (update URL query) |
| `BTreqGWAP:` | Sent on R/Tach connect (Wi-Fi AP query, replied `RDrespNAK` when inactive) |

Note that you do not need any write commands just to observe mute state.
The detector reports it in field 7 of the alert packet, so pressing the
button on the unit is a perfectly good way to test the read path.

---

## Known unknowns

Everything not yet worked out, in one place:

- Settings 2 entirely (all `ff` on tested unit).
- Most of settings 1, apart from the suspected K-band lockout block.
- The `0x2901` user description descriptors on every vendor
  characteristic. Never read. Might name things outright.
- Alert field 4 (`raw_signal`). Confirmed to be a fine-grained strength
  observed up to `146`, exact scale and units unknown.
- Alert field 1 (`alert_id`). Always `00`.
- Alert field 8 (`rcv_mode`). Always `0`.
- Alert field 7 value `5` (Blocked mute). Not yet observed on hardware.
- Telemetry field 4 (`scanCount`). Not a count. No idea what it is.
- POI distance units in telemetry field 1.
- POI `0x01` (speed camera) binary record on live hardware (`0x02` and
  `0x03` are now confirmed).
- Exact `BTreq` syntax for sensitivity mode changes (`Highway`, `City`,
  `Auto`). Legacy `CITY\r\n`, `HWY\r\n`, and `AA 55 ...` frames return
  `RDrespNAK`.
- The `isI9` flag in `parseAlertBandData`, which suggests the same parser
  handles another model.
- Why the first pairing attempt fails and the second one does not.

---

## Notes from doing this

- **Uniden chose a text protocol for real-time data and a binary one for
  the POI/camera stream.** Alerts arrive as `1,00,KA,3,33,33.7850,R,1` in
  UTF-8. The `15005991` stream uses big-endian IEEE 754 floats in TLV
  records.

- **Do not trust variable names in decompiled code.** Twice now, see the
  alert field notes above.

- **Always verify outbound framing on hardware.** Writing to `2d86686a`
  or appending `\r\n` on the R8w just gets you `RDrespNAK`.

- **The pairing situation is annoying.** The detector requires
  pairing, does not advertise unless you ask it to, gives you no
  indication of either, fails the first attempt for no reason, and then
  holds the link afterwards so your own code cannot connect. Four hours
  the first time. Rather less the second time, but only because I had
  written it all down.

- **Testing this required driving past the same school zone radar sign
  roughly 6 or 7 times.** My neighbours probably think I am casing the high
  school. I am not. I am a nerd with a radar detector and poor planning.

- **There is a 35.2 GHz Ka source somewhere in my house.** Found it while
  testing on a desk. Best guess is a door sensor or a neighbour's
  blind-spot monitor. It has been an unreasonably convenient test signal.

---

MIT licensed. Written by Aigis (P.R_Aigis), 2026.
