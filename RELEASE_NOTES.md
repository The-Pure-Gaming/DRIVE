# Drive v1.3.0

## Changed

- **Fits any screen:** the whole interface now scales to the screen size and orientation. Home, Maps, Music and Weather fit without scrolling.
- **Home grid:** always 6 spaces (3 by 2 in landscape, 2 by 3 in portrait). Card buttons and chips were tightened so they fit small cards.
- **Settings:** split into General, Screen and Permissions tabs so each fits on one screen.
- **Home screen editor:** compact two-column layout in landscape.
- Park my car buttons are now **Park** and **Find**.

## Notes

- Long lists (saved places, contacts, and the editor in portrait) scroll inside their own card when they run out of room.

---

# Drive v1.2.0

## New

- **Live location on the map:** the position dot now follows the GPS in real time and the map keeps it centred.
- **Recenter button:** appears after panning the map and snaps back to the current position.
- **Map zoom setting:** Wide, Normal or Close, in Settings. The default is closer than before.
- **Dark map style** that matches the dashboard, with zoom buttons on the Maps screen.

## Changed

- The in-app map now uses Leaflet with OpenStreetMap and CARTO tiles instead of an embedded frame. If the map library can't load, the app shows a Show my location button instead.

---

# Drive v1.1.0

## New

- **Home screen editor:** turn cards on or off and reorder them from the Edit button on Home or from Settings. A space meter caps the screen at 6 spaces, and cards that no longer fit are locked until you turn another off.
- **Nearby card:** one-tap fuel, food, coffee and parking searches.
- **Speed card:** live speed and compass direction. Uses km/h, or mph when °F is selected.
- **Call card and Phone screen:** add favourite contacts and call them in one tap.
- **Park my car card:** save where you parked and get walking directions back.
- **Saved places card:** one-tap trips to your saved places from Home.

## Changed

- Home is now a flexible card grid. The Navigate card is a full-width map with the search bar on top.
- The menu has a new Phone entry and scrolls on short landscape screens.

---

# Drive v1.0.0

First release of Drive, an Android Auto style car dashboard built as a gift. It installs as a fullscreen app on Android and can be packaged as an APK.

## Highlights

- **Startup sequence:** an animated ring and wordmark with a short synth chime. The chime can be switched off in Settings.
- **Home dashboard:** destination search, saved-place shortcuts, a Spotify card and a live weather card.
- **Live map preview:** the Home and Maps screens show a map centred on the device location, with a dark tint to match the interface.
- **Maps:** a roomy full-screen map panel. Destinations open as Google Maps directions.
- **Saved places:** add and delete places, stored on the device. One tap starts navigation.
- **Music:** opens Spotify, Liked Songs and search.
- **Weather:** current conditions and a 5-day forecast in °C or °F.
- **Settings:** driver name, temperature unit, 12/24 hour clock, startup sound, keep screen on and accent colour.
- **Permissions:** buttons for location, microphone and notifications, with clear status and guidance if one was blocked, plus an install button when the browser offers one.
- **Any orientation:** landscape uses a side rail and portrait uses a bottom bar. The app fills the whole screen, respects notches and gesture bars, and scrolls rather than cutting content off.
- **Offline shell:** the app opens without a connection. Weather and the live map need the internet.

## Fixes

- Fixed the map preview rendering as a blank box. The road-grid backdrop now draws correctly and acts as the fallback when the live map can't load.

## Known limitations

- Google Maps and Spotify open in their own apps because neither can be embedded.
- The live map and weather need the internet and the location permission.
- The microphone permission is reserved for the voice assistant, which is not built yet.

## Coming next

- Voice assistant
- Phone and messages shortcuts
- Now-playing controls

## Updating

Re-upload the folder to your host and rebuild the APK. If an older version is installed, remove it first so the phone loads the new files. Bump the cache name in `sw.js` on every release.
