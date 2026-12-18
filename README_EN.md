Chinese version: [README.md](https://github.com/turnede4wd/turnedeclaw-firmware/blob/main/README.md)

# IdeaClaw Connectors

This project ships connectors inside the IdeaClaw firmware, so you can operate external cloud platforms and code repositories with natural-language instructions. Platform credentials stay in device NVS and never appear in chat; operations use each platform's native MQTT/HTTPS protocol, and a Lua script sends raw HTTP only when no connector exists.

## Supported connectors

- OneNET: list datapoint specs, read latest properties, upload properties, query 7-day history, publish OneJSON telemetry.
- Blynk: read all virtual pins, publish DataStream values over MQTT, query history, check connectivity, log events.
- ThingSpeak: update channel fields and status, bulk-write entries, read feeds or the latest value of a field.
- GitHub: read files and directories, create or update files, issues and comments, latest release, dispatch Actions.

## Usage

Just ask in natural language, for example "read DHT11 once and upload it to OneNET" or "change README.md to hello world!". Connectors run with the saved credentials and report the actual platform response.
