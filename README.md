# Fluval Plant Pro 4.0 → Home Assistant (ESPHome)

Control a **Fluval Plant Pro 4.0** (a.k.a. Plant 4.0 / FluvalConnect) aquarium light from
**Home Assistant** over Bluetooth, using a cheap ESP32 as a BLE bridge — no cloud, no phone
app, no hub.

The Plant Pro 4.0 uses a **new, undocumented BLE protocol** (CBOR over a serial-port-style
service) that is completely different from the Plant 3.0 that existing community projects
support. This repo reverse-engineers it from the FluvalConnect app and turns it into a
plug-and-play ESPHome config. **Full protocol writeup: [docs/PROTOCOL.md](docs/PROTOCOL.md).**

## Features

- ✅ On / off
- ✅ Mode switch: Manual / Auto / Pro
- ✅ All 5 colour channels (Red, Blue, Cool White, Warm White, Amber), 0–100%
- ✅ **Auto schedule editing** — sunrise/sunset times + ramps, sleep time, and per-channel
  day + night levels, pre-loaded from the light and applied with one button
- ✅ **Pro schedule editing** — the full multi-point schedule as an editable text line
  (`HH:MM r,b,cw,ww,a; …`), read from and written back to the light
- ✅ Live two-way state — Home Assistant reflects changes made from the light or the app
- ✅ 100% local, exposed as native Home Assistant entities

Every mode is fully editable from Home Assistant; the complete protocol (all commands +
the Auto/Pro schedule byte layouts) is documented in [docs/PROTOCOL.md](docs/PROTOCOL.md).

## Hardware

- Any ESP32 with BLE + WiFi. Developed on a **Seeed XIAO ESP32-S3**.
- Place it within Bluetooth range of the light (≈ 3–5 m).

## Install

1. Install the [ESPHome](https://esphome.io/) add-on / CLI.
2. Copy [`esphome/fluval-plant-pro-4.yaml`](esphome/fluval-plant-pro-4.yaml) into your ESPHome config.
3. Find your light's BLE MAC (it advertises as `PlantPro_XXXXXX` — use nRF Connect, or the
   FluvalConnect pairing screen) and set it in the `fluval_mac:` substitution.
4. Add to your `secrets.yaml`:
   ```yaml
   wifi_ssid: "YourWiFi"
   wifi_password: "YourPassword"
   fluval_api_key: "<run: openssl rand -base64 32>"
   ```
5. Flash once over USB, then it updates over-the-air. It auto-connects to the light and
   appears in Home Assistant.

> Tip: force-close the FluvalConnect app / turn off the phone's Bluetooth when first
> connecting — the light only accepts one Bluetooth connection at a time.

## How it works

The ESP32 speaks the light's `FFF0` "BLE SPP" service: commands are a `0xD1` byte followed
by a small CBOR map (e.g. power on = `D1 A1 02 F5`), and the light reports state back as
`0xD2` + CBOR on the notify characteristic. The ESP32 parses those notifications so Home
Assistant always shows the true state. See [docs/PROTOCOL.md](docs/PROTOCOL.md).

## Contributing

Manual, mode, and full Auto/Pro schedule editing are implemented and verified against a
real light. Nice next steps: decoding the remaining status keys (14–22: weather/effects),
and captures from other Fluval models (Marine, Nano, etc.) — they likely share this
protocol with different channel counts.

## Credits & license

Protocol reverse-engineered from the FluvalConnect Android app for personal
interoperability. Not affiliated with or endorsed by Rolf C. Hagen / Fluval. "Fluval" is a
trademark of its owner. Licensed under the [MIT License](LICENSE).
