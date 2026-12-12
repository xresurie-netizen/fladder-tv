# fladder-tv

[Fladder](https://github.com/DonutWare/Fladder) v0.12.1 (GPL-3.0), built for the
web with a small patch so it works with a TV remote in a TV browser
(the living room VIDAA TV).

## What the patch changes (`patch/fladder-tv.patch`)

- `assets/config/config.json` gets a new `"htpcMode": true` option. On the web it
  turns on Fladder's existing HTPC mode (TV layout, remote focus navigation,
  on-screen keyboard), which upstream only enables through a desktop
  command-line flag.
- In HTPC mode on the web, the arrow keys move focus and Enter activates.
  Flutter's web defaults map the arrow keys to scrolling, so without this the
  remote does nothing.

- `"uiScale"` (web only, default 1.0): below 1.0 enlarges the whole UI, for
  reading from the sofa. Set to 0.7 here; edit config.json to tune, no rebuild.
- On the web, the remote's Back key pops the deepest open page first (e.g. a
  settings sub-page), the way Android's system Back does.

The video player is unchanged.

## Build

Flutter 3.50.1, from tag `v0.12.1` with the patch applied:

```sh
git apply patch/fladder-tv.patch
flutter pub get
flutter build web --release --build-number=1
```

`web/` is that build output, with `assets/config/config.json` set to the
Jellyfin server `http://192.168.0.22:8096`, `htpcMode` on and `uiScale` 0.7.

## Serve

Any static file server, e.g.:

```sh
python3 -m http.server 8097 --bind 0.0.0.0 --directory web
```
