# Waterdrop G3P600 — ESP32-H2 Super Mini, Zigbee

Zigbee port of the Wi-Fi firmware onto an **ESP32-H2 Super Mini**.

The original project is [twasilczyk/waterdrop-esphome](https://github.com/twasilczyk/waterdrop-esphome) by Tomasz Wasilczyk: an ESP32-S3, Wi-Fi, and a custom board with [74AHCT125](https://www.ti.com/product/SN74AHCT125) buffers. The UART protocol and frame parser come from that project. License: MIT, see [LICENSE](LICENSE).

This repository keeps that serial protocol. The board here is a third-party ESP32-H2 Super Mini (Zigbee, no Wi-Fi) and a 4-channel bidirectional level shifter.

## Hardware in this build

| Part | What it is | Link |
|---|---|---|
| Waterdrop G3P600 | Tankless under-sink RO system. UART is 9600 8N1 on the smart-faucet comm cable. | [waterdropfilter.com](https://www.waterdropfilter.com/products/waterdrop-reverse-osmosis-water-filtration-system) |
| ESP32-H2 | Espressif SoC on the Super Mini: Bluetooth LE and IEEE 802.15.4 (Zigbee / Thread), no Wi-Fi. The flashed chip was ESP32-H2FH4, 4 MB flash. | [espressif.com](https://www.espressif.com/en/products/socs/esp32-h2) |
| ESP32-H2 Super Mini | Third-party board, not an Espressif DevKit. ESPHome builds it with the `esp32-h2-devkitm-1` target. | [ESP32-H2-DevKitM-1 user guide](https://docs.espressif.com/projects/esp-dev-kits/en/latest/esp32h2/esp32-h2-devkitm-1/user_guide.html) |
| MH level shifter | Generic 4-channel bidirectional module. Each channel is an [onsemi BSS138](https://www.onsemi.com/products/discrete-power-modules/mosfets/small-signal-mosfets/bss138) with 10 kΩ pull-ups (marked 103). The same circuit is sold as [SparkFun BOB-12009](https://www.sparkfun.com/products/12009) and [Adafruit 757](https://www.adafruit.com/product/757). | [BSS138 datasheet](https://www.onsemi.com/pdf/datasheet/bss138-d.pdf) |
| ESPHome | Firmware framework. This build was compiled with 2026.11.3. Minimum in the YAML is 2026.5.0. | [esphome.io](https://esphome.io/) |

The 24 V power relay and the emergency valve from the original board are not part of this build.

## What it reports

The firmware reads the G3P600 over UART and publishes over Zigbee:

- TDS
- air temperature
- days since the last filter change
- remaining life of the CF, RO, and CB cartridges, in percent
- pump, flushing, and errors E01–E04
- a simulated open faucet, used when a refrigerator line makes the RO flush every few minutes

Fields the original author has not decoded are not exposed. Leave the faucet switch off unless that flush workaround is needed.

## Wiring

![Wiring: ESP32-H2, MH shifter, and the four filter wires](docs/wiring.svg)

RO connector, from the original schematic: 1 red 5 V, 2 white, 3 yellow, 4 black ground.

| Connection | Wire |
|---|---|
| GND of the ESP, GND of the shifter, and black | ground |
| ESP 5V pin and shifter HV | red, and only while USB is unplugged |
| ESP 3V3 pin | shifter LV only. This pin is the regulator output, not a power input |
| GPIO11 TX → LV2 → HV2 | yellow, data into the filter |
| GPIO10 RX ← LV1 ← HV1 | white, data out of the filter |

No series resistor. Power the board from USB or from the red wire on the 5V pin, never both. Connect red only after red-to-black measures about 5 V.

## Build

```bash
cd firmware
esphome compile waterdrop-h2-supermini.yaml
esphome upload waterdrop-h2-supermini.yaml --device /dev/cu.usbmodem1101
```

The node is mains-powered, so the firmware joins Zigbee as a router. If routes through this node break, set `router: false` in the YAML, flash again, and run the interview again.
