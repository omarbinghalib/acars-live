# Radio Live

Shows what a Radtel RT-950 Pro running Ferrite hears and decodes, live on a phone over Bluetooth, and switches the radio between jobs with one tap.

Open https://omarbinghalib.github.io/acars-live/ in Bluefy on an iPhone, or in a browser with Web Bluetooth. Turn on Bluetooth on the radio (MENU 0 9 2 1), tap Connect and choose the radio (it may appear as "walkie-talkie"), then tap Start in the section you want.

- **Aircraft:** ACARS messages, decoded where the layout is known, and a page per flight. Needs Ferrite 0.9.15.
- **Map:** aircraft and APRS stations, at the positions they sent themselves.
- **Spectrum:** the radio's band scope with a waterfall; pick a signal and listen. No Ferrite release up to 0.9.18 sends this to a phone; the [unofficial marine build](firmware/) does.
- **Team:** APRS stations with distance and direction, weather station readings, and messages. In this mode the radio itself can transmit (message replies, and beacons if set up).
- **Signals:** POCSAG pages, Morse IDs, and ships' calls and distress alerts on marine channel 70 (these with the [unofficial marine build](firmware/) only).

The page never keys the radio. Everything shown comes from the radio; the internet is used only for the map picture (OpenStreetMap tiles). What it hears is kept in the browser and sent nowhere.

Unofficial: not made or supported by the Ferrite project. Uses [@airframes/acars-decoder](https://github.com/airframesio/acars-decoder-typescript) (MIT; the notice is inside `index.html`).
Map by [Leaflet](https://leafletjs.com) (BSD-2-Clause) and [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors. Airport list from [OurAirports](https://ourairports.com/data/) (public domain).
