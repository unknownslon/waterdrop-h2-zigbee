# Home Assistant

[waterdrop-alerts.yaml](waterdrop-alerts.yaml) is a package other people can copy. It watches the three remaining-life sensors and notifies a phone.

- Below 25% and still at least 5% for 15 minutes: order that cartridge, once.
- Below 5% for 15 minutes: replace it, once.
- Every day at 10:00, while any cartridge is below 25%: a reminder.
- Above 30% again: clear that cartridge’s flags so the next wear cycle can notify.

Point `notify.mobile_app_phone` at your own notify service. Delete the `binary_sensor.quiet_hours_active` conditions if you do not use quiet hours. Entity ids assume the Zigbee2MQTT device was renamed to “Waterdrop RO”.

How the numbers are produced is in [waterdrop_serial_ro](../firmware/components/waterdrop_serial_ro/README.md). The install story is in the [root README](../README.md).
