# 📦 tefal_scale_ble

ESPHome configs for **Tefal GoodVibes** scale (BLE) + optional **BME280** sensor, for **ESP32 SuperMini** boards:
- **ESP32-H2 SuperMini** (Thread / OpenThread)
- **ESP32-S3 SuperMini** (Wi-Fi)

Includes:
- BLE client (handshake + keepalive)
- Weight parsing + smart routing (last / kids / moms / dads)
- Persistent values across reboot (globals restore)
- BME280 over I2C (temperature / humidity / pressure + mmHg template)

---

## ✅ Features

- ✅ Connects to Tefal scale via **BLE**
- ✅ Publishes sensors to **Home Assistant** via ESPHome API
- ✅ Keeps last known weights after reboot (persistent globals)
- ✅ Optional **BME280** (temp / humidity / pressure)
- ✅ Variants for **Thread (H2)** and **Wi-Fi (S3)**

---

## 🔌 Wiring – ESP32 SuperMini ↔ BME280 (I2C)

Wiring below matches the YAML config (SDA=GPIO8, SCL=GPIO9):

| BME280 | ESP32 SuperMini |
|------|------------------|
| **VCC** | **3V3** |
| **GND** | **GND** |
| **SDA / SDI** | **GPIO8** |
| **SCL / SCK** | **GPIO9** |
| CSB | NC |
| SDO | NC |

**ESPHome I2C config used:**
`i2c: { id: i2c_bme, sda: GPIO8, scl: GPIO9, frequency: 100kHz }`

> ⚠️ GPIO8 / GPIO9 are **strapping pins** on some ESP32 variants (incl. H2).  
> They work fine for I2C, but **avoid strong external pull-ups / pull-downs**.  
> Most BME280 breakouts already include I2C pull-ups.

**Wiring diagram (add your image in repo):**  
`![Wiring diagram - ESP32 SuperMini to BME280](assets/wiring-esp32-supermini-bme280.png)`

---

## 🧱 3D printed case

MakerWorld enclosure (useful for compact builds):  
https://makerworld.com/en/models/1554620-esp32-c6-mini-temperature-humidity-sensor-case?from=search#profileId-1633218

---

## ⚙️ ESPHome setup

### Secrets

Create `secrets.yaml` (in your ESPHome folder) and add:

- `wifi_ssid`, `wifi_password` (Wi-Fi boards)
- `ap_password` (fallback AP, optional)
- `api_key_tefal_*` (ESPHome native API encryption key)
- `tlv_thread` (Thread dataset TLV, H2 only)

Example keys (values are placeholders):
- `wifi_ssid: "YOUR_WIFI"`
- `wifi_password: "YOUR_WIFI_PASSWORD"`
- `ap_password: "StrongFallbackAPPass"`
- `api_key_tefal_h2: "BASE64_KEY"`
- `api_key_tefal_s3: "BASE64_KEY"`
- `tlv_thread: "THREAD_TLV_STRING"`

### Wi-Fi networking block (ESP32-S3)

Use this in the Wi-Fi YAML:

`wifi: { ssid: !secret wifi_ssid, password: !secret wifi_password, ap: { ssid: "tefal-scale-fallback", password: !secret ap_password } }`
`captive_portal:`
`mdns: { disabled: false }`

### Thread networking block (ESP32-H2)

Use this in the Thread YAML:

`network: { enable_ipv6: true }`
`openthread: { tlv: !secret tlv_thread }`

> You’ll need a **Thread Border Router** (e.g. HA + OTBR / SkyConnect / etc.)

---

## 🏠 Home Assistant

After flashing and connecting:
- Add the device via **Settings → Devices & services → ESPHome**
- Entities will appear for:
  - `Last Weight`, `Kids Weight`, `Moms Weight`, `Dads Weight`
  - `BME280 Temperature / Humidity / Pressure`
  - `Pressure mmHg` template (if enabled)

---

## 🩺 Troubleshooting

- **BLE won’t connect:** ensure scale is awake, confirm `mac_address`, and check ESPHome logs.
- **I2C not detected:** verify SDA/SCL wiring (GPIO8/GPIO9) and BME280 address (`0x76` vs `0x77`).
- **Strapping pin warnings:** normal when using GPIO8/9 on H2; avoid extra pull resistors.

---

## 📄 License

MIT License

## 🤝 Contributing

- PRs welcome:
- board variants
- better handshake / keepalive logic
- additional sensors / filtering logic
- improved wiring assets (SVG/PNG)
