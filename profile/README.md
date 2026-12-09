# Kymopsis

**mmWave radar and RF development kits, with open-source example projects.**

Kymopsis sells 60 GHz and 80 GHz radar development kits and RF parts for
engineers, makers and small teams. Each project below is a complete, buildable
example that shows one of our kits doing something useful, with wiring, firmware
and a step-by-step guide.

🌐 [kymopsis.com](https://kymopsis.com/?utm_source=github&utm_medium=org_profile&utm_campaign=org_readme)
· 📥 [Downloads (datasheets, guides)](https://kymopsis.com/downloads/?utm_source=github&utm_medium=org_profile&utm_campaign=org_readme)
· 🧮 [Free RF and radar calculators](https://kymopsis.com/tools/?utm_source=github&utm_medium=org_profile&utm_campaign=org_readme)
· 📡 [Radar Base web app and guide](https://radar.kymopsis.com)
· ▶️ [YouTube](https://www.youtube.com/@kymopsis)

## Open-source projects

| Project | What it does | Hardware | Kit |
|---|---|---|---|
| [**radar-base**](https://github.com/Kymopsis/radar-base) | Open firmware for the 60 GHz Radar Base: web app over USB or Wi-Fi, JSON results, MQTT + Home Assistant discovery, ESPHome component. Guide and web app: [radar.kymopsis.com](https://radar.kymopsis.com) | ESP32-S3, 60 GHz radar | [Radar Base dev kit](https://kymopsis.com/product/60ghz-ceiling-presence-radar-development-kit/?utm_source=github&utm_medium=org_profile&utm_campaign=radar-base) |
| [**radar-desk-buddy**](https://github.com/Kymopsis/radar-desk-buddy) | ESP32-S3 desk companion that follows you with a 60 GHz radar: turning figure, animated eyes, clock and weather, Telegram messages | ESP32-S3, 60 GHz radar (either board), 1.28" round LCD, 2 servos | "Presence, wall mount" application on either: [AiP sensor](https://kymopsis.com/product/60ghz-aip-gesture-radar-development-kit/?attribute_application=Presence%2C+wall+mount&utm_source=github&utm_medium=org_profile&utm_campaign=radar-desk-buddy) · [PCB-antenna DIY board](https://kymopsis.com/product/60ghz-ceiling-presence-radar-development-kit/?attribute_edition=DIY+board&attribute_application=Presence%2C+wall+mount&utm_source=github&utm_medium=org_profile&utm_campaign=radar-desk-buddy) |
| [**radar-auto-lock**](https://github.com/Kymopsis/radar-auto-lock) | Locks your PC when you walk away and wakes it when you come back, as a USB or Bluetooth keyboard. No camera, no app | ESP32-S3, 60 GHz radar (either board) | "Presence, wall mount" application on either: [AiP sensor](https://kymopsis.com/product/60ghz-aip-gesture-radar-development-kit/?attribute_application=Presence%2C+wall+mount&utm_source=github&utm_medium=org_profile&utm_campaign=radar-auto-lock) · [PCB-antenna DIY board](https://kymopsis.com/product/60ghz-ceiling-presence-radar-development-kit/?attribute_edition=DIY+board&attribute_application=Presence%2C+wall+mount&utm_source=github&utm_medium=org_profile&utm_campaign=radar-auto-lock) |

More projects are on the way. Watch this organization to get notified.

## Free calculators and reference code

| Project | What it answers | Try it in a browser |
|---|---|---|
| [**rf-math**](https://github.com/Kymopsis/rf-math) | RF bench and radar formulas in dependency-free JavaScript with tests: VSWR and return loss, dBm to watts, cable loss, attenuator pads, waveguide cutoff, free-space path loss, antenna far field, FMCW, radar equation, array beamwidth | [12 free calculators with live plots](https://kymopsis.com/tools/?utm_source=github&utm_medium=org_profile&utm_campaign=rf-math) |
| [**radar-basics-sim**](https://github.com/Kymopsis/radar-basics-sim) | Python FMCW radar simulator with one worked example per chapter: beat frequency, range-Doppler maps, angle of arrival, MIMO virtual arrays, CFAR, MUSIC | [FMCW](https://kymopsis.com/tools/fmcw-radar-calculator/?utm_source=github&utm_medium=org_profile&utm_campaign=radar-basics-sim) · [radar range equation](https://kymopsis.com/tools/radar-range-equation-calculator/?utm_source=github&utm_medium=org_profile&utm_campaign=radar-basics-sim) · [angle resolution](https://kymopsis.com/tools/radar-angle-resolution-calculator/?utm_source=github&utm_medium=org_profile&utm_campaign=radar-basics-sim) · [Radar Principles series](https://kymopsis.com/series/radar-principles/?utm_source=github&utm_medium=org_profile&utm_campaign=radar-basics-sim) |

## Getting help

- Questions about a project: open an issue in that project's repository.
- Questions about a kit, an order or volume pricing:
  [support@kymopsis.com](mailto:support@kymopsis.com) or the
  [B2B / custom quote form](https://kymopsis.com/b2b/?utm_source=github&utm_medium=org_profile&utm_campaign=org_readme).

Health and presence outputs in our examples are experimental and not intended
for medical use.
