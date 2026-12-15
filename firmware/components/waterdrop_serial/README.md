# waterdrop_serial

UART frame codec for the Waterdrop G3P600 comm cable. Tomasz Wasilczyk wrote this. It is unchanged in purpose from [his repository](https://github.com/twasilczyk/waterdrop-esphome).

9600 8N1. The RO unit sends frames on its own. Checksums and the packed message layout live in `frame.*` and `message.h`. His note in `message.h` still applies: the RO counts a day as about 24 hours and 5 minutes, and it stores timer values to EEPROM once a day.

This folder does not know about Zigbee or GPIO pins. The board wiring is in the [root README](../../../README.md).
