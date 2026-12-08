<p align="center">
  <img src="images/hero.png" alt="Fluval Plant Pro 4.0 → Home Assistant" width="100%">
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-ESP32-0e4d6e">
  <img alt="Built with ESPHome" src="https://img.shields.io/badge/built%20with-ESPHome-000000?logo=esphome">
  <img alt="Home Assistant" src="https://img.shields.io/badge/Home%20Assistant-native%20API-41BDF5?logo=homeassistant&logoColor=white">
  <img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-22c3c9">
</p>

# Fluval Plant Pro 4.0 → Home Assistant

Control a **Fluval Plant Pro 4.0** (a.k.a. Plant 4.0 / FluvalConnect) aquarium light from
**Home Assistant** over Bluetooth, using a cheap ESP32 as a bridge — **no cloud, no phone
app, no hub.**

The Plant Pro 4.0 speaks a **new, undocumented Bluetooth protocol** (CBOR over a serial-port
service) that is completely different from the older Plant 3.0 that existing community
projects support. This project reverse-engineers that protocol from the FluvalConnect app
and turns it into a plug-and-play ESPHome configuration. The full protocol is written up in
**[docs/PROTOCOL.md](docs/PROTOCOL.md)** — as far as we know, the first public documentation of it.

## ✨ Features

- **On / off** and **mode switching** — Manual / Auto / Pro
- **All 5 colour channels** (Red, Blue, Cool White, Warm White, Amber), 0–100 %
- **Native weather effects** — Thunderstorm, Lightning, Sun and lightning, and Colour cycle
- **Auto schedule editing** — sunrise & sunset times + ramp durations, a sleep/off time,
  and per-channel **day** and **night** levels — pre-loaded from the light, saved with one button
- **Pro schedule editing** — the full multi-point schedule as an editable text line
  (`HH:MM r,b,cw,ww,a; …`), read from and written back to the light
- **Live two-way state** — Home Assistant always mirrors the light, even when you change it
  from the physical unit or the app
- **100 % local** — everything is exposed as native Home Assistant entities

## 🧠 How it works

<p align="center"><img src="images/architecture.png" alt="Architecture" width="92%"></p>

An ESP32 connects to the light over Bluetooth LE (vendor service `FFF0`), translates Home
Assistant commands into the light's CBOR protocol, and relays everything to Home Assistant
over Wi-Fi using the native ESPHome API.

<p align="center"><img src="images/protocol.png" alt="Protocol" width="92%"></p>

---

## 🛠️ Setup — step by step

### 1. What you need

| Thing | Notes |
|-------|-------|
| An **ESP32** board with BLE + Wi-Fi | Developed on a **Seeed XIAO ESP32-S3**; any ESP32 works (adjust the `esp32:` board key). |
| A **USB cable** | To flash the board the first time. |
| **Home Assistant** | With the **ESPHome** add-on/integration installed. |
| Your light's **Bluetooth MAC** | See step 3. |

Place the ESP32 within Bluetooth range of the light (≈ 3–5 m) once it's set up.

### 2. Get the config

Download / clone this repo and copy [`esphome/fluval-plant-pro-4.yaml`](esphome/fluval-plant-pro-4.yaml)
into your ESPHome configuration folder (in the ESPHome dashboard: **＋ New device → Skip →**
edit the YAML, or drop the file in `/config/esphome/`).

### 3. Find your light's Bluetooth MAC

The light advertises as **`PlantPro_XXXXXX`**. Get its MAC address with either:

- the free **nRF Connect** app (scan → find `PlantPro_…` → copy the address), or
- the **FluvalConnect** app's pairing screen.

> ⚠️ The light only allows **one** Bluetooth connection at a time. Close FluvalConnect / turn
> off your phone's Bluetooth while the ESP32 is connecting, or it won't see the light.

### 4. Fill in your details

At the top of the YAML, set your light's MAC:

```yaml
substitutions:
  name: aquarium-fluval
  friendly_name: Aquarium Fluval
  fluval_mac: "AA:BB:CC:DD:EE:FF"   # <-- your light's BLE MAC
```

Create a `secrets.yaml` next to it (see [`esphome/secrets.yaml.example`](esphome/secrets.yaml.example)):

```yaml
wifi_ssid: "YourWiFi"
wifi_password: "YourPassword"
fluval_api_key: "REPLACE"   # generate with:  openssl rand -base64 32
```

### 5. Flash it

- In the **ESPHome dashboard**: **Install → Plug into this computer** the first time.
- Or use **[web.esphome.io](https://web.esphome.io)** in Chrome/Edge to flash over USB.

After the first flash, all future updates are **over-the-air** — no cable needed.

### 6. Add to Home Assistant

ESPHome devices are auto-discovered. Go to **Settings → Devices & Services**, and **Add** the
newly-found `aquarium-fluval` device (it'll ask for the encryption key you set — that's
`fluval_api_key`). You'll get ~20 entities: the light switch, 5 channel sliders, the three
mode buttons, and the full Auto/Pro editor.

### 7. Use it

- **Manual mode:** flip **Light** on and drag the 5 colour sliders.
- **Effects:** choose one of the four fixture-native scenes from **Effect**; choose **None** to return to static channel control.
- **Auto mode:** the light runs a sunrise → day → sunset → night → sleep cycle. Edit the
  **Auto** entities (times, ramps, day/night levels), then press **Apply Auto Schedule**.
- **Pro mode:** edit the **Pro Schedule** text — `HH:MM r,b,cw,ww,a;` per point (levels
  0–100) — then press **Apply Pro Schedule**.

> The editors are pre-filled with the schedules already stored on your light, so pressing
> **Apply** without changing anything is a safe no-op.

*(Want a ready-made dashboard? A tile layout for all of the above drops straight onto a
Home Assistant Sections view — see the entity names in the YAML.)*

---

## 🎨 Channel order

On a Plant Pro 4.0 the default channel order is **1 Red · 2 Blue · 3 Cool White · 4 Warm
White · 5 Amber**. Verify on your unit and rename the `Channel N` entities to suit.

## 🤝 Contributing

Manual, mode, full Auto/Pro schedule editing, and the APK-defined native effect selector are
implemented. Core control and schedules were verified against a real light; effect commands
still benefit from additional fixture testing. Good next steps: decoding the remaining
scheduled-effect and miscellaneous status keys (15–22), and
captures from other Fluval models (Marine, Nano, etc.) — they likely share this protocol with
different channel counts. Issues and PRs welcome.

## 📜 Credits & license

Protocol reverse-engineered from the FluvalConnect Android app for personal
interoperability. Not affiliated with or endorsed by Rolf C. Hagen / Fluval; "Fluval" is a
trademark of its owner. Released under the [MIT License](LICENSE).
