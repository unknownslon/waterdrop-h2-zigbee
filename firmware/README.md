# Firmware

ESPHome project for the ESP32-H2 Super Mini. Build and flash from this directory. Wiring, power rules, and the reason for this port are in the [root README](../README.md).

```bash
esphome compile waterdrop-h2-supermini.yaml
esphome upload waterdrop-h2-supermini.yaml --device /dev/cu.usbmodem1101
```

`waterdrop-h2-supermini.yaml` is the board config: Zigbee router, UART at 9600 8N1, GPIO11 TX, GPIO10 RX. The key `board: esp32-h2-devkitm-1` is only the ESP-IDF target name ESPHome accepts. The soldered board is a Super Mini.

[components](components/) holds the local ESPHome components. Do not commit `.esphome/`, a virtualenv, or `secrets.yaml`.
