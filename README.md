# DripCheck

A small web app that tells you whether tonight's cold means it's time to drip your taps to keep pipes from freezing.

**Live:** https://dripcheck.oksure.cc

## What it does

- Checks the next ~30 hours of forecast for your location and splits it into morning, afternoon, evening and overnight.
- Gives a plain YES / NO answer: YES if any period is forecast to reach your low-temperature threshold (default −12 °C, adjustable from −30 °C to 0 °C).
- Uses your device's location, or a city you search for.
- Shows Celsius or Fahrenheit.
- Optional push notifications: once per cold spell, a daily morning summary, or before each cold period.
- Installs to your home screen as a Progressive Web App and keeps working offline once loaded.

## How it's built

- All app files live in `DripCheck/`.
- Plain HTML, CSS and JavaScript in a single `index.html`. No framework, no build step.
- Forecast and city search from the [Open-Meteo](https://open-meteo.com/) forecast and geocoding APIs (no API key needed).
- `sw.js` is a service worker that caches the app shell for offline use and shows push notifications.
- `manifest.webmanifest` and the icons make it installable.
- Push subscriptions go to a separate Cloudflare Worker backend, set in `push-config.js`. That backend's code is not in this repo.
- Illustrated artwork lives in `images/`.

## Running it locally

There's nothing to install or build. Serve the `DripCheck` folder over HTTP (the service worker won't register from `file://`):

```sh
cd DripCheck
python3 -m http.server 8000
```

Then open http://localhost:8000.

Location and the service worker work on `localhost`. Push notifications also need the backend in `push-config.js` to be reachable from your local origin.

## How this was made

Concept, design, and illustration by me; built with help from Claude Code.
