# waterdrop_serial_ro

RO driver on top of [waterdrop_serial](../waterdrop_serial/). Tomasz Wasilczyk wrote the parser. This port only changes what is published.

The driver waits for command C2, then updates the sensors and replies. It does not poll the filter first.

Zigbee gets the decoded values: TDS, air temperature, days since the last filter change, CF/RO/CB remaining percent, pump, flushing, E01–E04, and the simulated-faucet switch. Total life, remaining life in days, and the health flags stay internal so the Zigbee device stays small. Undecoded fields stay off unless `report_unknown_values` is turned on in the YAML.

Cartridge phone alerts are not in this folder. They are in [home-assistant/waterdrop-alerts.yaml](../../../home-assistant/waterdrop-alerts.yaml).
