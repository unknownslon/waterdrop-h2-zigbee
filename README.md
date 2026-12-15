# Waterdrop G3P600 — ESP32-H2 Super Mini, Zigbee

Порт Wi‑Fi прошивки на плату **ESP32-H2 Super Mini** и **Zigbee**.

Оригинал: [twasilczyk/waterdrop-esphome](https://github.com/twasilczyk/waterdrop-esphome) — Tomasz Wasilczyk, ESP32-S3, Wi‑Fi, своя плата с буферами 74AHCT125. Протокол UART и разбор кадров взяты оттуда. Лицензия MIT, текст в [LICENSE](LICENSE).

This repository is a derivative of that Wi‑Fi project. The serial protocol and frame parser remain Tomasz Wasilczyk's work. The board here is an ESP32-H2 Super Mini (Zigbee, no Wi‑Fi) with an MH bidirectional level shifter.

## Что делает

Читает с блока Waterdrop G3P600 по UART 9600 8N1 и отдаёт в Zigbee:

- TDS
- температура воздуха
- дни с последней замены фильтра
- остаток ресурса CF, RO и CB, %
- насос, промывка, ошибки E01–E04
- имитация открытого крана (обход коротких промывок после линии холодильника)

Сырые поля, которые автор ещё не расшифровал, в Zigbee не выводятся. Реле питания 24 В и аварийный клапан из оригинальной платы здесь не используются.

## Провода

Разъём блока, как в схеме автора: 1 красный 5 В, 2 белый, 3 жёлтый, 4 чёрный земля.

| Куда | Что |
|---|---|
| GND | земля ESP, земля MH, чёрный |
| 5V ESP и HV MH | красный, только без USB |
| 3V3 ESP | только вход LV на MH, это выход стабилизатора |
| GPIO11 TX → LV2 → HV2 | жёлтый, данные в фильтр |
| GPIO10 RX ← LV1 ← HV1 | белый, данные из фильтра |

На MH резисторы 103 — это подтяжки 10 кОм, отдельный последовательный резистор не нужен. Питание платы либо от USB, либо от красного провода на пин 5V. Оба сразу не подключать. Красный не подключать, пока между красным и чёрным не будет около 5 В.

## Сборка

Нужен ESPHome 2026.5 или новее, в этой сборке проверялось на 2026.11.3.

```bash
cd firmware
esphome compile waterdrop-h2-supermini.yaml
esphome upload waterdrop-h2-supermini.yaml --device /dev/cu.usbmodem1101
```

Узел постоянно под питанием, поэтому прошивка включает режим Zigbee-роутера. Если после присоединения маршруты в сети ломаются, в yaml поставьте `router: false`, прошейте заново и заново пройдите interview.
