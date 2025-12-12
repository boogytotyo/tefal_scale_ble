# tefal_scale_ble

Firmware & configurații ESPHome pentru integrarea cântarului Tefal GoodVibes prin BLE pe module ESP32-S3, ESP32-H2 și versiuni Wi-Fi.

Acest proiect se ocupă de:
- conectarea și citirea datelor din cântar prin Bluetooth Low Energy (BLE),
- publicarea în Home Assistant,
- includerea senzorului BME280 pentru temperatură/umiditate/atmosferă,
- versiuni pentru Thread (ESP32-H2) și Wi-Fi (ESP32-S3 / WROOM32).

# 🚀 Caracteristici

✅ BLE client pentru Tefal GoodVibes
✅ Smart logică de filtrare a greutății (kids / moms / dads)
✅ Persistent storage (restore după reboot)
✅ BME280 I2C (temperatură / presiune / umiditate)
✅ OTA & API securizat pentru Home Assistant
✅ Fallback AP & captive portal pentru module Wi-Fi
✅ Documentație de configurare inclusă
