# Privacy Policy — BZ Companion

**Effective date: 28 December 2026**

BZ Companion ("the app") is an open-source companion app for Toyota/BYD EVs. This policy describes what data the app handles.

## Data the app collects

**Vehicle telemetry.** Battery, charging and trip data read from your vehicle (via the head unit or an OBD2 Bluetooth adapter). Stored **locally on your device** by default.

**Cloud sync (optional, off by default).** If you enable cloud backup, the app sends to our server (carbridge.neardo.work):
- your email address — used only for sign-in via one-time code;
- a device identifier (random UUID and a hardware fingerprint derived from Android's device ID) — used to link backups to your devices;
- your vehicle telemetry and trip history — to back it up and restore it on your devices;
- your charging records — time, battery percentage and energy of each charge, plus what you enter yourself: price, charging-station meter reading and the name of the place;
- your electricity prices from the app settings — home price and the dates it applies from, other tariffs with the names you give them, and the currency;
- daily battery summaries — one record per day with cell voltage spread, lowest and highest cell voltages, the numbers of the lowest and highest cells, battery temperature, insulation resistance and odometer reading. Each record is kept for 10 years, or until you delete your account.

Data in transit is protected with HTTPS.

## What we do NOT do

- No ads, no analytics, no tracking SDKs.
- No location collection: the app never sends your coordinates to our server or anyone else. A place name you type into a charging record is stored as text, exactly as you entered it.
- No sale or sharing of data with third parties. The only exception is a battery passport link that you create yourself, see below.
- No data leaves your device unless you enable cloud sync.

## Battery passport links (optional)

If you create a battery passport link, anyone who has the link can open a page with a summary for your car: make and model, odometer reading, battery health, battery production date and type, cell voltages, insulation resistance, battery temperature, and monthly distance, energy use and charging totals. The page does not show your VIN, battery serial number, email address, location, place names, prices or device identifiers.

The link works for 30 days, and you can extend it or switch it off in the app at any time. Switching it off, or requesting deletion of your account, stops the link at once and deletes the summary stored for it. The summary of an expired link is deleted within a day. No link exists unless you create one.

## Permissions

- **Bluetooth** — to connect to your OBD2 adapter.
- **Location** — to calculate sunrise and sunset for the automatic light/dark theme and, on Android 11 and older, because the system requires it to scan for Bluetooth adapters. Your location is stored on your device and never leaves it.
- **Internet / network state** — cloud sync only.

## Data deletion

Uninstalling the app removes all local data. Deleting your account also deletes your cloud data, including charging records, everything you entered in them, your electricity prices, daily battery summaries, and battery passport links.

To delete your account and cloud data, use the account deletion page: https://carbridge.neardo.work/delete-account. Sign in there with a one-time code sent to your email and confirm. The data is permanently deleted after a 30-day grace period, during which you can cancel the request. You can also contact us at the address below.

## Contact

2570824@mail.ru

## Changes

Updates to this policy will be published at this URL with a new effective date.
