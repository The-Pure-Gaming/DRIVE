# Drive

A car dashboard app in the style of Android Auto. Big touch targets, a dark interface, and a short startup animation with a soft chime. Built as a single-page web app (PWA) that installs on a phone or tablet and can be packaged as an Android APK.

## Features

- **Startup sequence:** an animated ring and wordmark with a short synth chime, which can be switched off in Settings.
- **Home:** navigation search, saved-place shortcuts, a Spotify card and a live weather card.
- **Maps:** a full-screen map panel. Destinations open as Google Maps directions.
- **Places:** add and delete saved places, stored on the device.
- **Music:** opens Spotify, Liked Songs and search.
- **Weather:** current conditions and a 5-day forecast from the device location, with °C/°F.
- **Settings:** driver name, temperature unit, 12/24 hour clock, startup sound, keep screen on, accent colour.
- **Permissions:** buttons to allow location, microphone and notifications, plus an install button when the browser offers one.
- **Responsive:** landscape uses a side rail, portrait uses a bottom bar. Fills the whole screen and respects notches and gesture bars.
- **Offline shell:** a service worker caches the app so it opens without a connection. Weather still needs the internet.

## Project structure

```
index.html      App (HTML, CSS and JS in one file)
manifest.json   PWA manifest (name, icons, orientation)
sw.js           Service worker (caches the app shell)
icon-192.png    App icon
icon-512.png    App icon
```

## Run locally

Service workers and geolocation need HTTPS or `localhost`, so serve the folder rather than opening the file directly:

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Deploy

Any static host works. With Netlify, drag the folder onto [Netlify Drop](https://app.netlify.com/drop) and you get an HTTPS URL straight away.

## Install on a phone

Open the deployed URL in Chrome and choose **Add to Home Screen**. It launches fullscreen like a native app.

## Build an APK

1. Deploy the app so it has a public HTTPS URL.
2. Go to [pwabuilder.com](https://www.pwabuilder.com), paste the URL and choose **Android**.
3. Download the generated package and install the APK on the phone.

When you update the app, bump the cache name in `sw.js` (for example `drive-v4` to `drive-v4`) so devices pick up the new version.

## Customising

- **Name and colours:** change them in the app under Settings.
- **Defaults:** edit the `D` object near the top of the script in `index.html`.
- **Default places:** edit the `P` array in the same script.
- **App name and icons:** edit `manifest.json` and replace the PNG icons.

## Permissions

| Permission | Used for |
| --- | --- |
| Location | Local weather |
| Microphone | Reserved for the planned voice assistant |
| Notifications | Reminders and alerts |

If a permission was blocked, enable it in the phone's Settings under Apps, Drive, Permissions.

## Limitations

- Google Maps and Spotify open in their own apps, because neither can be embedded. The Maps panel is a stylised backdrop, not a live map.
- Weather data comes from [Open-Meteo](https://open-meteo.com), which needs no API key.

## Roadmap

- [ ] Voice assistant
- [ ] Phone and messages shortcuts
- [ ] Now-playing controls

## License

Its a Christmas present. Idgaf.
