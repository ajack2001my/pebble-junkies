# pebble-junkies

A simple watchface for the Pebble family of smartwatches. Tested with Pebble Time Steel, feedback and reports are welcome.

Watchface was vibe coded using CloudPebble and OpenCode.

Version: **2.0.0**

## Features

- Time and date, with 12h/24h clock and selectable date format
- Four quadrant tiles, each set to one of: Off, Battery, Steps, Heart Rate, Rain %, Temperature, or Weather (icon + temp)
- Weather from Open-Meteo (no API key), using GPS or a manual city name
- Optional day/night colour switching based on sunrise and sunset
- 64-colour palette for foreground and background, configurable from the phone app

## Supported platforms

Aplite, Basalt, Chalk, Diorite, Emery, Gabbro, Flint.

Steps and heart rate need Pebble Health enabled in the phone app. Heart rate also needs a watch with a heart-rate sensor. On Aplite (no HealthService) those tiles show 0 or `--`.

## Building

The project is laid out for the Pebble SDK 3 / CloudPebble build:

```
appinfo.json        app manifest (must be at the project root)
package.json        project manifest
wscript             build script
src/c/main.c        watchface (C)
src/pkjs/index.js   config page and weather (PebbleKit JS)
```

Import the project into CloudPebble (zip upload), then run **Compilation → Run Build**.

## Changelog

### 2.0.0

Fixes from a full code review:

- **Build:** HealthService code is compiled out on Aplite, so the Aplite target now builds. Fixed an `int32` format-string error in the steps tile.
- **Steps:** counter widened to 32 bits, so counts above 32,767 no longer wrap.
- **Heart rate:** the minute-history request now uses a valid time range, and invalid records are skipped. The capability check uses a 2-hour window, because the watch keeps heart-rate history only briefly.
- **Weather:** the refresh timer resets only when weather data arrives, so the configured interval is respected. Weather values are read as 32-bit numbers to match what PebbleKit JS sends.
- **Icons:** WMO snow codes (71–77) now draw the snow icon instead of the rain icon.
- **Settings:** removed unused fields (latitude/longitude, location name, extra quadrant fields). Settings version is now 4, so existing users are reset to defaults once.
- **Config page:** fallback colours corrected to black where they were previously transparent. Version label updated to 2.0.0.
- **Robustness:** dropped or failed phone messages are logged, and the phone side waits for the `ready` event before sending.
- **Manifests:** versions aligned to 2.0.0, `flint` target added, `location` capability added, `appinfo.json` moved to the project root.
- **Cleanup:** removed unused code and duplicated time lookups, and fixed a duplicated comment.

### 1.0.7.2

- Previous release (see git history).
