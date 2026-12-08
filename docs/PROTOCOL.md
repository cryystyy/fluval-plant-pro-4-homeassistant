# Fluval Plant Pro 4.0 BLE Protocol

Reverse-engineered from the **FluvalConnect** Android app (v1.0.15) by decompiling it
and confirmed live against a real light. This is the "new generation" Fluval protocol
used by the **Plant Pro 4.0 / Plant 4.0** family — it is **completely different** from
the documented Plant 3.0 protocol.

## GATT layout

The light advertises as `PlantPro_XXXXXX`. It exposes a **"BLE SPP"** (serial-port-over-BLE)
vendor service:

| UUID  | Handle | Properties        | Role                                  |
|-------|--------|-------------------|---------------------------------------|
| `FFF0`|        | service           | Fluval SPP service                    |
| `FFF1`|  0x0F  | notify            | **Status/notifications** from light   |
| `FFF2`|  0x12  | write, write-NR   | **Commands** to the light             |
| `FFF3`|  0x14  | notify, write     | Unused by control (module data blob)  |

> There is *no* encryption on the control channel. (The 100-byte high-entropy blob on
> `FFF3` is module housekeeping and is never used by the app for control — an easy red
> herring.) The Plant 3.0's old service `1000/1001/1002` also exists but is unused here.

## Frame format

Every control frame is:

```
[header byte] + CBOR(map)
```

CBOR = RFC 8949 Concise Binary Object Representation. The map is `{ key: value, ... }`.

| Header | Direction | Meaning                          |
|--------|-----------|----------------------------------|
| `0xD1` | app → light (write FFF2) | command / set          |
| `0xD2` | light → app (notify FFF1) | status report         |
| `0xD0` | app → light | **read request** (special, see below) |

(The app also has a WiFi/MESH/TCP transport that wraps the same CBOR in a 4-byte
`lightTcpCode` + `0xD1` header or an `id:123;type:property_set;param:...` string. Over
plain BLE the light uses the single-byte `0xD1`/`0xD2` headers above.)

## Commands (write to FFF2)

Values 0–100 encode as CBOR unsigned ints: `0x00`–`0x17` for 0–23, or `0x18 <byte>` for 24–255.
Booleans: `0xF5` = true, `0xF4` = false.

| Action              | CBOR map            | Bytes on the wire            |
|---------------------|---------------------|------------------------------|
| Power ON            | `{2: true}`         | `D1 A1 02 F5`                |
| Power OFF           | `{2: false}`        | `D1 A1 02 F4`                |
| Mode → Manual       | `{1: 0}`            | `D1 A1 01 00`                |
| Mode → Auto         | `{1: 1}`            | `D1 A1 01 01`                |
| Mode → Pro          | `{1: 2}`            | `D1 A1 01 02`                |
| Set one channel     | `{key: val, 14: 0}` | `D1 A2 0<key> <val> 0E 00`   |
| Set all channels    | `{3:c1,4:c2,5:c3,6:c4,7:c5,14:0}` | `D1 A6 03 c1 04 c2 05 c3 06 c4 07 c5 0E 00` |
| Native effect       | `{14: effect_id}`    | `D1 A1 0E 00..04`            |
| Read all parameters | (special)           | `D0 FF`                      |

**Channel keys:** `3,4,5,6,7` = channels 1..5. On a Plant Pro 4.0 the default order is
`1 Red, 2 Blue, 3 Cool White, 4 Warm White, 5 Amber` (verify on your unit).
Key `14` (`0x0E`) with value `0` accompanies channel writes (a commit/flag field).

### Native effects

FluvalConnect exposes four effects for Plant Pro / mesh controllers through key `14`:

| ID | Effect |
|----|--------|
| `0` | None / static channel control |
| `1` | Thunderstorm |
| `2` | Lightning |
| `3` | Sun and lightning |
| `4` | Colour cycle |

For example, Lightning is `D1 A1 0E 02`. The light reports the active effect
with the same key in `D2` status frames. Writing static channel values with
`14: 0`, or selecting **None**, leaves the active effect.

Channel brightness only takes visible effect in **Manual** mode; send `D1 A1 01 00`
first if the light is in Auto/Pro.

Example — set Red (ch1) to 100%: `D1 A2 03 18 64 0E 00`
(`A2` map(2), key `03`, value `18 64`=100, key `0E`, value `00`).

## Status reports (notify on FFF1)

Sent by the light on any state change, and as a full dump in response to `D0 FF`.
Header `0xD2` then a CBOR map. Small-int/bool keys of interest:

| Key | Meaning                       |
|-----|-------------------------------|
| 1   | mode (0 Manual/1 Auto/2 Pro)  |
| 2   | power (bool)                  |
| 3–7 | channel 1–5 level (0–100)     |
| 8–13| Auto/Pro schedule fields (byte-strings — see below) |
| 14  | native effect (0 None/static, 1–4 as listed above) |
| 15–22| scheduled-effect and miscellaneous fields (byte-strings) |

A real full dump (`D0 FF` response), map of 16 pairs, light on, all channels 100%,
Manual mode:

```
d2 b0 00 0e 01 00 02 f5 03 18 64 04 18 64 05 18 64 06 18 64 07 18 64
08 43 0d 00 a0  09 43 15 03 26  0a 42 15 05  0b 45 38 38 37 3b 3c
0c 45 00 0c 00 00 00  0d 58 39 ...(57-byte blob)...  0f 00 50 00 25 64 64
11 00 50 00 25 64 64  12 00 51 05 1f 64 64  13 1e 51 05 26 64 64
14 1e 30 00 24 44 46  15 00 11 00 00  16 0e 15 0a ...
```

A robust parser must CBOR-skip byte-string values (major type 2, `0x40`+len) to stay
aligned; keys 3–7 always appear early as small ints.

## Auto mode schedule — fully decoded ✅

Auto mode is a sunrise/sunset simulator. Written as `D1` + CBOR map with **byte-string**
values (`0x43` = 3-byte string, `0x42` = 2-byte, `0x45` = 5-byte):

```
D1 A5
  08 43 <sunrise_h> <sunrise_m> <sunrise_ramp_min>   # ramp UP to day levels
  09 43 <sunset_h>  <sunset_m>  <sunset_ramp_min>    # sunset_time = when ramp DOWN ends
  0A 42 <sleep_h>   <sleep_m>                        # or  FF FF  = no sleep-off
  0B 45 <d1> <d2> <d3> <d4> <d5>                     # day levels, 5 channels, 0-100
  0C 45 <n1> <n2> <n3> <n4> <n5>                     # night levels, 5 channels, 0-100
```

- **Sunrise:** at `sunrise_time`, channels ramp up over `sunrise_ramp` minutes to the day levels.
- **Sunset:** channels ramp down to the night levels, finishing at `sunset_time`, over `sunset_ramp` minutes.
- **Sleep:** at `sleep_time` the light turns fully off; `FF FF` disables it (stays at night levels).
- Times are `hour, minute`; ramps and levels are single bytes.

The app builds these in `LightKxtKt.createLightAutoExportValue` (MESH branch): dayTime =
`{morningStart/60, morningStart%60, morningEnd-morningStart}`, etc.

## Pro mode schedule — fully decoded ✅

Pro mode is an arbitrary list of time-points, each with its own 5-channel levels. Written
as `D1` + CBOR `{13: <blob>}` where the blob is:

```
[N]  then N points of 7 bytes each:  [hour] [minute] [c1] [c2] [c3] [c4] [c5]
```

Total blob length = `7*N + 1`. Encoded as a CBOR byte-string (`0x58 <len>` for len ≥ 24).
Example frame for 8 points: `D1 A1 0D 58 39 08 <point0..7>`. Levels 0–100.

(The app has a separate WiFi/TCP Pro encoding under keys 120/121/122; the BLE light uses
the single key-13 blob above via `createLightTimeValue(true, 13, blob)`.)

## Status keys 0, 15–22

The `D0 FF` full dump also contains key `0` (a param count) and keys `15`–`22`
(`0x0F`–`0x16`) carrying scheduled-effect and miscellaneous settings as short
byte-strings. Key `14` is now decoded above. The remaining fields are not needed
for immediate effect control and still require hardware validation.

## Notes for implementers

- No handshake, pairing or auth is required — connect, subscribe to `FFF1`, write to `FFF2`.
- The light stops advertising while any central (phone app, another ESP) is connected;
  only one BLE central at a time.
- On the ESP32-S3, keep BLE scanning low duty-cycle (e.g. 30ms/320ms, passive) or the
  Home Assistant API connection starves and drops.
- Do **not** publish raw notification bytes as a Home Assistant text_sensor state — the
  bytes aren't valid UTF-8 and will break the native API. Parse them internally instead.
