# shelby-plant-updates

Over-the-air firmware updates for Shelby's talking plant (ESP32-S3).

The plant reads `version.json` from this repo every night around 3 AM and a few minutes after it
powers on. If the version is newer than what it runs, it downloads the `.bin`, installs it and
restarts, keeping its Wi-Fi, name and settings.

Update link the plant uses:
https://raw.githubusercontent.com/treyfish/shelby-plant-updates/main/version.json

Only firmware lives here. No keys, passwords or Wi-Fi details, ever.
