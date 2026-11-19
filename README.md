# Pureplay Connect - launch monitor wire protocol

Version 1

Pureplay Connect is an open, compact binary protocol a launch monitor can use to send shot
data to Pureplay over TCP on port 9760.

By using the Pureplay Connect protocol you agree to the Pureplay Connect Terms in TERMS.md.

---

## Overview

- Roles. Two peers: the device (the launch monitor) and the host (Pureplay).
- Transport. The device connects to the host over TCP: the host listens and the
  device connects to it. For other transport layers (BTLE, USB etc), contact the Pureplay dev
  team directly.
- Two data streams, paired downstream. Ball flight and club delivery are separate
  messages correlated by a shared ShotId. A ball-only monitor simply never sends
  club messages.
- Bidirectional. The device streams telemetry and state; the host sends commands
  (club selection, arm/disarm, ball type, shot context, strict mode).
- Optional fields are first class. Every telemetry message carries a validity
  bitmask so a device sends only what it actually measured.

---

## 1. Conventions

- Endianness: all multi byte values are little endian.
- Field types used below:
  - integer - unsigned; its width in bytes is given by each field's Size.
  - float - a 4 byte floating point value. A field whose validity bit is clear
    should be sent as 0.0; the receiver ignores it either way.
  - bitfield - an integer whose individual bits are flags.
  - byte - a single unsigned byte.
- Units:
  - speed - m/s
  - angles - degrees
  - spin - RPM
  - distance - metres
  - face impact point - millimetres from the sweet spot
- Sign conventions:

  | Quantity | Negative means | Positive means |
  |---|---|---|
  | HLA, FaceAngle, ClubPath | left of the target line | right of the target line |
  | VLA, AttackAngle | downward | upward |
  | BackSpinRPM | topspin | backspin |
  | SideSpinRPM | curves left (draw/hook) | curves right (fade/slice) |
  | SpinAxis | tilted left (draw/hook) | tilted right (fade/slice) |
  | ImpactPointX | toward the heel | toward the toe |
  | ImpactPointY | below face centre | above face centre |

  SpinAxis 0 = pure backspin, -90 / +90 = pure left / right sidespin.
  TotalSpinRPM is a magnitude and is never negative.

- Strings: a single length byte (0 to 255) followed by that many UTF-8 bytes.
  No null terminator.

---

## 2. Frame format

Every message - telemetry, command, or state - is one frame:

| Offset | Size | Field | Notes |
|---|---|---|---|
| 0 | 2 | Magic | 0x50 0x4C ("P","L") |
| 2 | 1 | Version | protocol major version - 1 |
| 3 | 1 | Reserved | must be 0 |
| 4 | 1 | Type | message type (section 3) |
| 5 | 2 | Length | integer, byte count of Payload (0 to 65535) |
| 7 | N | Payload | type specific (sections 4, 5) |
| 7+N | 4 | CRC32C | Castagnoli CRC over bytes 0 to 7+N-1 (header and payload) |

Fixed 7 byte header plus 4 byte trailer = 11 bytes of overhead. The frame is self
delimiting (length prefixed), so a reader can split frames out of the TCP byte
stream.

The CRC32C detects truncation and corruption. When a receiver sees a bad magic or
a CRC mismatch it must drop one byte and resynchronise (scan forward until the
magic and CRC line up on a real frame boundary), not skip the whole frame. The
length field may be the corrupt part, or the magic a false match inside other
data, so skipping Length bytes can swallow the start of the next good frame.

---

## 3. Message types

Device to host:

| Type | Name | Meaning |
|---|---|---|
| 0x01 | Hello | device identity and capabilities |
| 0x02 | Heartbeat | liveness; connection state, ready state, battery snapshot |
| 0x04 | StrictModeAck | reply to SetStrictMode: accepted or refused (section 5.7) |
| 0x10 | BallData | ball flight reading |
| 0x11 | ClubData | club reading (optional per shot) |
| 0x12 | ReadyState | ready state transition |
| 0x1F | Error | device side error / nack |

Host to device:

| Type | Name | Meaning |
|---|---|---|
| 0x81 | HelloAck | host acknowledgement of the handshake |
| 0x82 | Ping | keepalive request (device replies with Heartbeat) |
| 0x90 | SetClubInfo | selected club and handedness |
| 0x91 | SetDetect | arm / disarm ball detection |
| 0x92 | SetBallType | marker / markerless |
| 0x93 | SetShotContext | the coming shot's distance to the target (section 5.5) |
| 0x94 | SetStrictMode | an event or tournament round is in progress; the device must acknowledge (section 5.7) |

An unknown Type should be answered with an Error and otherwise ignored (forward
compatibility).

---

## 4. Telemetry payloads

Both telemetry messages use a fixed size payload: every field is always present
on the wire, and the ValidMask states which fields the device actually measured.
This keeps parsing branch free and makes forward compatible field appends trivial
(section 6). Every field after ValidMask is a float (4 bytes), except the one
optional field, EstimatedMask (section 4.4), which sits at the end of each
payload and may be left off.

### 4.1 BallData (0x10) - payload 34 bytes (36 with EstimatedMask)

| Offset | Size | Field | |
|---|---|---|---|
| 0 | 4 | ShotId | integer, per session, increasing from 1 (see below) |
| 4 | 2 | ValidMask | bitfield, bits below |
| 6 | 4 | BallSpeedMS | |
| 10 | 4 | VLA | vertical launch angle |
| 14 | 4 | HLA | horizontal launch angle |
| 18 | 4 | TotalSpinRPM | |
| 22 | 4 | BackSpinRPM | |
| 26 | 4 | SideSpinRPM | |
| 30 | 4 | SpinAxisDeg | |
| 34 | 2 | EstimatedMask | bitfield, optional (section 4.4) |

ValidMask bits: 0 = BallSpeed, 1 = VLA, 2 = HLA, 3 = TotalSpin, 4 = BackSpin,
5 = SideSpin, 6 = SpinAxis.

Spin gap fill (host side). A device sends whatever spin components it measured and
clears the rest. The host derives the missing ones:

- if TotalSpin absent but back and side present: TotalSpin = sqrt(Back^2 + Side^2)
- if SpinAxis absent but back and side present: SpinAxis = atan2(Side, Back) in degrees

This is why there is no "supports spin axis" capability - the mask plus this math
covers every reporting style.

ShotId. It only pairs a ClubData with its BallData; the host compares ids for
equality and nothing else, so order and gaps do not matter. After 0xFFFFFFFF
wrap to 1. Never send 0.

### 4.2 ClubData (0x11) - payload 38 bytes (40 with EstimatedMask)

Send only if the monitor measured club delivery. Omitting it entirely is valid.

| Offset | Size | Field | |
|---|---|---|---|
| 0 | 4 | ShotId | integer - must equal the paired BallData ShotId |
| 4 | 2 | ValidMask | bitfield, bits below |
| 6 | 4 | ClubHeadSpeedMS | |
| 10 | 4 | SmashFactor | omit (clear bit) to let the host derive it |
| 14 | 4 | DynamicLoftDeg | |
| 18 | 4 | FaceAngleDeg | |
| 22 | 4 | ClubPathDeg | |
| 26 | 4 | AttackAngleDeg | |
| 30 | 4 | ImpactPointXMM | mm from sweet spot, +toe / -heel |
| 34 | 4 | ImpactPointYMM | mm from sweet spot, +high / -low |
| 38 | 2 | EstimatedMask | bitfield, optional (section 4.4) |

ValidMask bits: 0 = ClubHeadSpeed, 1 = SmashFactor, 2 = DynamicLoft,
3 = FaceAngle, 4 = ClubPath, 5 = AttackAngle, 6 = ImpactPointX, 7 = ImpactPointY.

### 4.3 Pairing rule

Ball and club for one swing carry the same ShotId. The device emits BallData
first, then ClubData if it has it. The host pairs by ShotId, and if SmashFactor
was not sent it derives SmashFactor = BallSpeedMS / ClubHeadSpeedMS. A ClubData
that arrives before its BallData is held for up to 5 seconds, then dropped.
ClubData may follow its BallData at any time before the next shot's BallData,
with other frames between.

### 4.4 Measured vs estimated (EstimatedMask)

ValidMask says a field carries a value. EstimatedMask says which of those values
the device estimated rather than measured, for example spin derived from a model
when a markerless ball gave no spin reading. Its bits are the same as the
message's ValidMask bits, and a bit means nothing unless the matching ValidMask
bit is also set.

- Optional. Leave it off (send the 34 or 38 byte payload) when every value was
  measured. A missing mask and a mask of 0 mean the same thing.
- Outside strict mode the host uses estimated values like measured ones.
- In strict mode (section 5.7) the host discards every estimated field, exactly
  as if its ValidMask bit were clear. So a device does not need a separate
  strict mode path for estimates: mark them honestly and the host drops them.

---

## 5. State, command and handshake payloads

### 5.1 Hello (0x01)

| Size | Field | |
|---|---|---|
| 1 | ProtocolVersion | highest wire version the device supports |
| 2 | DeviceCaps | bitfield (below) |
| 1+n | DeviceName | string (see section 1) |
| 1+n | Firmware | string |
| 1+n | BrandId | string, present only if HasBrandId (section 5.8) |
| 1+n | SerialNumber | string, present only if HasSerialNumber |

DeviceCaps bits: bit 4 = BatteryPowered, bit 5 = HasBrandId, bit 6 =
HasSerialNumber. All other bits are reserved and must be 0. A device that is not
battery powered and sends neither string sends DeviceCaps = 0.

SerialNumber is the unit's serial as printed on it, for diagnostics and customer
support; the host writes it to its log. It is a label, not a credential.

### 5.2 HelloAck (0x81)

| Size | Field | |
|---|---|---|
| 1 | ProtocolVersion | the lowest common version the host selected |
| 2 | HostCaps | integer, reserved (0) |
| 1 | Reserved | byte, reserved (0) |

### 5.3 Heartbeat (0x02)

| Size | Field | |
|---|---|---|
| 1 | ConnectionState | see section 9 |
| 1 | ReadyState | see section 9 |
| 1 | Battery | 0 to 100, or 0xFF = unknown |

Liveness is host driven and adaptive: the host sends a Ping (0x82) only after the
device has been silent for about 4 seconds, and the device must reply with a
Heartbeat. Any frame the device sends - telemetry, ready state, or an unsolicited
Heartbeat - resets this timer, so a device that is actively streaming is never
pinged. The host treats more than 8 seconds without any frame from the device as
a lost link and drops the connection. The only hard requirement on the device is
to answer each Ping. Battery is only surfaced by the host when the device set the
BatteryPowered capability; a device on external power sends 0xFF.

### 5.4 ReadyState (0x12)

| Size | Field |
|---|---|
| 1 | ReadyState (see section 9) |

Push this on every ready state transition (do not wait for the next heartbeat).

### 5.5 Commands (host to device)

| Message | Payload |
|---|---|
| SetClubInfo (0x90) | Handedness (byte), Club (byte) - both in section 9 |
| SetDetect (0x91) | Mode (byte): 0 = disarm, 1 = arm |
| SetBallType (0x92) | BallType (byte, section 9) - a single mode device ignores it |
| SetShotContext (0x93) | DistanceToTargetM (float) - see below |
| Ping (0x82) | (empty) - host sends after about 4 s of device silence; the device must reply with a Heartbeat |

SetShotContext. The straight line distance, in metres, from the ball to the target
of the coming shot: the pin on a course, or the drill target in a practice mode.
The host sends it immediately before each SetDetect(1), so the sequence a device
sees for every shot is SetClubInfo (when the club changed), SetShotContext,
SetDetect(1). A value of 0 or less (or NaN) means the host does not know the
distance. The message is advisory: a device that measures the same way for every
shot ignores it. It exists for devices whose capture mode depends on shot length
(a radar that switches to a chipping or putting mode within a few tens of metres,
say) so they can select the mode before the ball is struck instead of guessing
from the club. Future fields append after the distance (section 6).

### 5.6 Error (0x1F)

| Size | Field |
|---|---|
| 2 | Code (integer) |
| 1+n | Message (string) |

Code 0 is a generic error. Code 2 is StrictModeRequired (section 5.7). Code 3
is BrandRejected (section 5.8). Other values are reserved.

### 5.7 Strict mode (SetStrictMode 0x94 / StrictModeAck 0x04)

Strict mode tells the device that the shots it is about to deliver count for an
event or tournament: a round whose score is recorded on the Pureplay platform
against other players. While it is on, the device must deliver measured data
only: no clamping, smoothing, interpolation or substitution of any field it
reports, and nothing synthesised for a field it did not measure (leave the
ValidMask bit clear, or set its EstimatedMask bit and the host discards it;
section 4.4). A device that cannot meet that, or does not
implement the message, must say so; the host will not take shots from it.

| Message | Payload |
|---|---|
| SetStrictMode (0x94, host to device) | bStrict (byte): 1 = a recorded round is in progress, 0 = it is over |
| StrictModeAck (0x04, device to host) | bAccepted (byte, 0 or 1), Reason (string: empty when accepted, a short human readable reason when refused) |

Rules:

- The host sends SetStrictMode(1) when a recorded round begins, and again after
  every handshake (Hello then HelloAck) while one is in progress, so a disconnect
  and reconnect always repeats the exchange.
- The device answers every SetStrictMode with exactly one StrictModeAck.
- The host accepts BallData and ClubData only after StrictModeAck(1) on the
  current link. Telemetry that arrives between SetStrictMode(1) and the ack is
  discarded.
- If the device refuses, or does not send a well formed StrictModeAck within 5
  seconds (a generic Error reply from a device that does not know the message
  counts as silence), the host sends Error(2, StrictModeRequired) and closes the
  link. The device may reconnect; the handshake and the strict mode exchange then
  run again.
- SetStrictMode(0) ends the gate. The device acknowledges it the same way; the
  host does not wait for that ack.
- A StrictModeAck with nothing outstanding is ignored.
- Strict mode is per link: a device starts every new link with it off and waits
  for the host's SetStrictMode(1). Acceptance never carries across a reconnect,
  and a device that was in strict mode when the link dropped must not assume it
  still is.
- A device that always delivers raw measurements simply answers 1 to every
  SetStrictMode.

Enumerations are wire frozen. Club, Handedness, BallType, ConnectionState and
ReadyState are serialised as single byte values in section 9. Adding new
enumerators is allowed; renumbering existing ones is a major version change.

### 5.8 Getting listed under your brand name (BrandId)

The game's launch monitor list has one entry per brand. A device appears there
under its maker's name once the host knows the brand:

1. Pick a brand id: 1 to 64 characters of A-Z a-z 0-9 . - _ (for example
   `acme`). Compared case insensitively. It never changes once devices ship.
2. Send it in Hello: set DeviceCaps bit 5 (HasBrandId) and write BrandId after
   Firmware.
3. Register the brand with the host, either way:
   - Drop-in file (no game release needed). Your installer writes one UTF-8
     JSON file per brand:

     ```json
     { "id": "acme", "name": "Acme Golf" }
     ```

     into `%ProgramData%\Pureplay\LaunchMonitors\` on Windows, or
     `~/Library/Application Support/Pureplay/LaunchMonitors/` on macOS, under
     any file name ending `.json`. `name` (1 to 48 characters) is what the
     player sees in the list and is saved as their choice, so do not rename it
     later. The game reads the folder at start-up.
   - Listed by Pureplay. Ask us to add the brand to the game's own list; it
     ships in the next release and needs no file on the player's PC.

   A built-in entry wins a name clash: a file whose `name` matches a launch
   monitor the game already lists, or a brand Pureplay lists, is ignored.

While a brand entry is selected, the host accepts only a Hello whose BrandId
matches it. Any other, or none, gets Error(3, BrandRejected) and the link is
closed; the player is told to pick the device's own entry. The id is a label,
not a credential.

---

## 6. Versioning and extensibility

- Every frame carries the Version byte; Hello and HelloAck negotiate the lowest
  common version.
- Appending a new optional telemetry field: add it after the existing fields and
  define a new ValidMask bit. Old receivers read the prefix they know and use
  Length to skip the tail - no version bump needed. The same holds for command
  payloads such as SetShotContext.
- Reordering or resizing existing fields, or renumbering any enum below, is a
  breaking change and requires a major version bump.

---

## 7. Handshake sequence

```
Device                         Host
  |  --- TCP connect -------->  |   (host listens; device connects)
  |  --- Hello ------------->   |
  |  <------------ HelloAck --  |
  |                             |   Connected
  |  <---- SetStrictMode(1) --  |   (host, only while a recorded round is in progress)
  |  --- StrictModeAck(1) -->   |   (refusal or 5 s silence: Error(2), link closed)
  |  --- ReadyState -------->   |
  |  <------- SetClubInfo ----  |   (host, when the club changes)
  |  <----- SetShotContext ---  |   (host, before every arm)
  |  <------- SetDetect(1) ---  |
  |  --- BallData(ShotId=n) ->  |
  |  --- ClubData(ShotId=n) ->  |
  |  <------- SetDetect(0) ---  |   (ball in flight)
  |  <------------- Ping -----  |   (host, after ~4 s of silence)
  |  --- Heartbeat -------->    |   (device reply; >8 s silence drops the link)
  |  <---- SetStrictMode(0) --  |   (host, when the recorded round ends)
  |  --- StrictModeAck(1) -->   |
```

---

## 8. CRC32C reference

Castagnoli CRC-32 (reflected polynomial 0x82F63B78), initial value 0xFFFFFFFF,
final XOR 0xFFFFFFFF, computed over the frame header and payload (the bytes
preceding the 4 byte trailer), stored little endian.

Pseudocode (crc is a 32 bit unsigned value):

```
crc = 0xFFFFFFFF
for each byte in (header + payload):
    crc = crc XOR byte
    repeat 8 times:
        if (crc AND 1) is nonzero:
            crc = (crc >> 1) XOR 0x82F63B78
        else:
            crc = crc >> 1
result = crc XOR 0xFFFFFFFF        // store as 4 little endian bytes
```

---

## 9. Enum values (frozen)

These single byte values are part of the wire contract.

ConnectionState - 0 Disconnected, 1 Connecting, 2 Connected, 3 Reconnecting,
4 Error.

ReadyState - 0 NotReady, 1 Ready, 2 BallDetected, 3 Processing.

Handedness - 0 Right, 1 Left.

BallType - 0 Marker, 1 Markerless.

Club -
0 Driver;
1 to 8 Wood2 to Wood9;
9 to 16 Hybrid2 to Hybrid9;
17 to 25 Iron1 to Iron9;
26 PitchingWedge, 27 GapWedge, 28 SandWedge, 29 LobWedge;
30 Putter;
255 Unknown (reserved: the host does not know the club).

The host is the only sender of Club (in SetClubInfo). A device that receives a
value it does not recognise, including 255, must treat the club as unknown and
use its default capture mode, never refuse the command or drop the link. New
clubs are appended after 30.

---

## 10. Worked examples

Byte accurate frames (spaces added for readability). All values little endian.

BallData - ShotId 1, all fields valid (mask 0x007F), BallSpeed 64.0 m/s, VLA
12.5, HLA -1.5, TotalSpin 2500, BackSpin 2450, SideSpin -300, SpinAxis -6.98
(a slight draw: launched left, spin axis tilted left):

```
50 4C 01 00 10 22 00 01 00 00 00 7F 00 00 00 80 42 00 00 48 41
00 00 C0 BF 00 40 1C 45 00 20 19 45 00 00 96 C3 29 5C DF C0 72 2F 20 B3
```

50 4C magic, 01 version, 00 flags, 10 type, 22 00 length = 34, payload (34
bytes), 72 2F 20 B3 CRC32C.

ClubData - ShotId 1, all valid (mask 0x00FF), ClubHeadSpeed 47.5, Smash 1.347,
DynamicLoft 14.2, FaceAngle -0.8, ClubPath 2.1, AttackAngle -3.4, ImpactX 5.0 mm,
ImpactY -2.0 mm:

```
50 4C 01 00 11 26 00 01 00 00 00 FF 00 00 00 3E 42 7F 6A AC 3F
33 33 63 41 CD CC 4C BF 66 66 06 40 9A 99 59 C0 00 00 A0 40 00 00 00 C0 5D D2 D9 F1
```

Hello - version 1, caps 0x0010 (BatteryPowered), name "ACME LM", firmware "1.0":

```
50 4C 01 00 01 0F 00 01 10 00 07 41 43 4D 45 20 4C 4D 03 31 2E 30 C0 C9 B1 D0
```

HelloAck - version 1, HostCaps 0, Reserved 0:

```
50 4C 01 00 81 04 00 01 00 00 00 64 CA B4 DA
```

Ping - empty payload:

```
50 4C 01 00 82 00 00 D0 A9 7C 7D
```

SetShotContext - 142.5 m to the pin, and distance unknown (0.0):

```
50 4C 01 00 93 04 00 00 80 0E 43 6B C8 7B 66
50 4C 01 00 93 04 00 00 00 00 00 EA C3 AC 4B
```

SetStrictMode - on (1) and off (0):

```
50 4C 01 00 94 01 00 01 61 7C D8 FB
50 4C 01 00 94 01 00 00 62 FF B3 09
```

StrictModeAck - accepted with an empty reason, and refused with reason
"Not supported":

```
50 4C 01 00 04 02 00 01 00 FA A6 89 42
50 4C 01 00 04 0F 00 00 0D 4E 6F 74 20 73 75 70 70 6F 72 74 65 64 1B 9D FD 27
```

Error - code 2 StrictModeRequired, message "Strict mode required" (what the host
sends before closing the link):

```
50 4C 01 00 1F 17 00 02 00 14 53 74 72 69 63 74 20 6D 6F 64 65 20 72 65 71 75
69 72 65 64 31 B3 14 C5
```

## Licence

- Example code and code samples in this repository, including code blocks in the documentation: [MIT](LICENSE).
- The specification and other documentation: [CC BY 4.0](LICENSE-docs.md).

"Pureplay" and the Pureplay logos are trademarks of Pureplay Golf. These licences do not grant
permission to use them, or to suggest that a product is endorsed or certified by Pureplay.
