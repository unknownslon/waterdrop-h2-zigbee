# Components

Local ESPHome components loaded by `waterdrop-h2-supermini.yaml`. The frame parser and RO driver come from [twasilczyk/waterdrop-esphome](https://github.com/twasilczyk/waterdrop-esphome). See the [root README](../../README.md).

| Folder | Role |
|---|---|
| [cxxflags](cxxflags/) | Shared C++ warning flags for the ESP-IDF build |
| [waterdrop_serial](waterdrop_serial/) | UART frames, checksum, and message layout |
| [waterdrop_serial_ro](waterdrop_serial_ro/) | RO driver: parses frames and publishes the Zigbee sensors |

The faucet component from the original project is not included. This install does not use the smart faucet.
