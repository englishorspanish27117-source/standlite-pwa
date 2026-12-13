# StandLite

Installable PWA version of the supplied browser game.

## Run locally

Serve this directory over `localhost` (service workers do not work from `file://`):

```sh
python3 -m http.server 8000
```

Open `http://localhost:8000` in a browser. On a phone, use an HTTPS host, then choose **Install app** (Android/Chrome) or **Add to Home Screen** (iOS/Safari).

The Three.js library is included locally, so the game and its app shell can run offline after the first page load.
