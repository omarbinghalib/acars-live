# ACARS Live

Shows the ACARS messages a Radtel RT-950 Pro running Ferrite decodes, live on a phone over Bluetooth, with the fields it can read explained.

Open https://omarbinghalib.github.io/acars-live/ in Bluefy on an iPhone, or in a browser with Web Bluetooth.

1. The radio needs Ferrite 0.9.15 or newer. Turn on Bluetooth: MENU 0 9 2 1.
2. Tap Connect and choose the radio (it may appear as "walkie-talkie").
3. Tap Start listening, or press MENU 0 3 8 on the radio.

Receive only. Messages are kept in the browser and sent nowhere.

Unofficial: not made or supported by the Ferrite project. Uses [@airframes/acars-decoder](https://github.com/airframesio/acars-decoder-typescript) (MIT; the notice is inside `index.html`).
