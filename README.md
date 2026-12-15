# Waterdrop G3P600 — ESP32-H2 Super Mini, Zigbee

Zigbee port of [twasilczyk/waterdrop-esphome](https://github.com/twasilczyk/waterdrop-esphome) by Tomasz Wasilczyk. The UART protocol and frame parser are his work, under the MIT license in [LICENSE](LICENSE). His board is an ESP32-S3 with Wi-Fi and [74AHCT125](https://www.ti.com/product/SN74AHCT125) buffers. This one is an ESP32-H2 Super Mini and a 4-channel level shifter.

## Why this fork

The filter is already installed, and the house already has a Zigbee network. The node sits under the sink on permanent power, so it should be a Zigbee router, not another Wi-Fi device and not a custom PCB.

The original firmware does not build for the ESP32-H2. This port keeps his protocol and drops the parts this install does not have: the Wi-Fi stack, the 24 V supply relay, and the emergency valve.

What changed:

- ESP32-H2 Super Mini instead of ESP32-S3. The chip has Zigbee and no Wi-Fi.
- One MH level shifter instead of the 74AHCT125 board.
- Power comes from the filter’s own 5 V comm wire. No extra supply, no 24 V tap, no second converter.
- The smart faucet is not in the water path. Its cable is cut and used only as the UART lead, with the colors left so the original wiring can be put back.
- Zigbee exposes the decoded values only. The fields he has not decoded stay off the radio, which keeps the device small enough for Zigbee2MQTT to interview.
- TX and RX follow his schematic: yellow into the filter, white out of it.

## This install

I bought a [Waterdrop G3P600](https://www.waterdropfilter.com/products/waterdrop-reverse-osmosis-water-filtration-system) and installed it. I do not use the smart faucet that comes with it. Drinking water goes through a combined Bluewater faucet, and that faucet takes a larger tube than the one in the Waterdrop kit.

The kit’s faucet line is 1/4 inch PE. The Bluewater side needed 3/8 inch, so I added a John Guest [PI011223S](https://www.johnguest.com/us/en/od-tube-fittings/acetal-gray/threaded-connectors/male-connector-nptf-thread): 3/8 inch OD push-fit on one end, 3/8 inch NPTF male thread on the other. The Allegro listing calls it “3/8 x 3/8”, which is those two ends, not a tube-to-tube coupler. Bought here: [Allegro, PI011223S](https://allegro.pl/oferta/pi011223s-john-guest-zlaczka-wkrecana-3-8-x-3-8-9401312489).

The ESP is powered from the filter’s 5 V comm wire, on purpose, so there is no extra power supply.

I opened the smart faucet. The connector is glued to the display, so I did not unplug it. I cut the cable and left the colors in place, so the original faucet wiring can be restored.

## Hardware

| Part | What it is | Link |
|---|---|---|
| Waterdrop G3P600 | Tankless under-sink RO system. The comm cable is 5 V, ground, and 9600 8N1. | [waterdropfilter.com](https://www.waterdropfilter.com/products/waterdrop-reverse-osmosis-water-filtration-system) |
| ESP32-H2 | Chip on the Super Mini: Bluetooth LE and IEEE 802.15.4, no Wi-Fi. The flashed part was ESP32-H2FH4 with 4 MB flash. | [espressif.com](https://www.espressif.com/en/products/socs/esp32-h2) |
| ESP32-H2 Super Mini | The board that was soldered. Third-party, not an Espressif kit. | [ESP32-H2](https://www.espressif.com/en/products/socs/esp32-h2) |
| MH level shifter | 4-channel bidirectional module. Each channel is an [onsemi BSS138](https://www.onsemi.com/products/discrete-power-modules/mosfets/small-signal-mosfets/bss138) with 10 kΩ pull-ups marked 103. Same circuit as [SparkFun BOB-12009](https://www.sparkfun.com/products/12009) and [Adafruit 757](https://www.adafruit.com/product/757). | [BSS138 datasheet](https://www.onsemi.com/pdf/datasheet/bss138-d.pdf) |
| John Guest PI011223S | 3/8 inch OD tube to 3/8 inch NPTF male. Gray acetal, food-grade nitrile O-ring. | [John Guest](https://www.johnguest.com/us/en/od-tube-fittings/acetal-gray/threaded-connectors/male-connector-nptf-thread) |
| ESPHome | This build was compiled with 2026.11.3. The YAML asks for 2026.5.0 or newer. | [esphome.io](https://esphome.io/) |

## What it reports

The RO unit sends frames on its own. The firmware answers after command C2. It does not poll first. Zigbee then shows:

- TDS
- air temperature
- days since the last filter change
- remaining life of the CF, RO, and CB cartridges, in percent
- pump, flushing, and errors E01–E04
- a simulated open faucet

His note on the day counter: the RO treats a day as about 24 hours and 5 minutes, and it writes timer values to EEPROM once a day. A power cycle clears the count for the current day.

The undecoded fields stay internal. Leave the faucet switch off. It exists for his refrigerator-line case, where the RO starts flushing every few minutes until it sees the faucet open. This install does not use that faucet.

His other warning: the barrel supply on the RO is 24 V, not 12 V. This build never touches it. The only filter power used here is the 5 V pin on the comm cable.

## Wiring

![Wiring: ESP32-H2, MH shifter, and the four filter wires](docs/wiring.svg)

RO connector, from his schematic: 1 red 5 V, 2 white, 3 yellow, 4 black ground.

| Connection | Wire |
|---|---|
| GND of the ESP, GND of the shifter, and black | ground |
| ESP 5V pin and shifter HV | red, and only while USB is unplugged |
| ESP 3V3 pin | shifter LV only. This pin is a regulator output, not a power input |
| GPIO11 TX → LV2 → HV2 | yellow, data into the filter |
| GPIO10 RX ← LV1 ← HV1 | white, data out of the filter |

No series resistor. The 103 parts on the MH board are the 10 kΩ pull-ups. Power the board from USB or from the red wire, never both. Connect red only after red-to-black measures about 5 V.

## Build

```bash
cd firmware
esphome compile waterdrop-h2-supermini.yaml
esphome upload waterdrop-h2-supermini.yaml --device /dev/cu.usbmodem1101
```

The node is mains-powered, so it joins Zigbee as a router. If routes through this node break, set `router: false` in the YAML, flash again, and run the interview again.

## Home Assistant alerts

The RO unit already sends the numbers. Home Assistant only watches the three remaining-life sensors and notifies a phone. Errors E01–E04 stay as sensors. The faucet switch is not part of the alerts.

Each cartridge has two one-shot flags, “order sent” and “replace sent”.

| When | What happens |
|---|---|
| Remaining stays below 25% and at least 5% for 15 minutes | One “order a cartridge” notification. The order flag turns on. |
| Remaining stays below 5% for 15 minutes | One “replace the cartridge” notification. Both flags turn on. |
| Every day at 10:00, while any cartridge is still below 25% | A reminder. Below 5% the text says to replace it. From 5% to 25% it says to order it. |
| Remaining rises above 30% | Both flags for that cartridge turn off, so the next wear cycle can notify again. |

Quiet hours are optional. In this house the first three automations do not run while `binary_sensor.quiet_hours_active` is on. The reset does not care about quiet hours.

Use your own notify action. The pattern for the order notification is:

```yaml
triggers:
  - trigger: numeric_state
    entity_id:
      - sensor.waterdrop_ro_cf_remaining
      - sensor.waterdrop_ro_ro_remaining
      - sensor.waterdrop_ro_cb_remaining
    below: 25
    for:
      minutes: 15
actions:
  - variables:
      eid: "{{ trigger.entity_id }}"
      pct: "{{ trigger.to_state.state | float(100) }}"
  - condition: template
    value_template: "{{ 5 <= pct | float(100) < 25 }}"
  - action: notify.mobile_app_phone
    data:
      title: Order a filter
      message: "{{ eid }} is at {{ pct | float(0) | round(0) }}%."
```

Repeat that shape for the 5% replace alert, the 10:00 reminder, and the reset above 30%. Keep one pair of flags per cartridge so a value that jitters around the threshold does not notify all day.
