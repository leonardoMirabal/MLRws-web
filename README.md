# MLRws Stereo sample manager (beta)

A web app to load samples onto, and download tracks from, a Music Thing
Modular Workshop Computer running MLRws, over USB (Web Serial). It also sets
each track's pan, filter and CV routing.

Open it at <https://leonardomirabal.github.io/MLRws-web/>, in Chrome, Edge or
another Chromium browser (Safari and Firefox have no Web Serial).

Works with:

- **MLRws Stereo** 2.0 (16 MB program card): 12-bit PCM, mono or stereo
  tracks.
- **MLRws** 1.2.x and earlier (Dune Desormeaux's original firmware).

The app reads the card's info header and follows its track format and flash
layout; it refuses any upload that doesn't fit the card before a byte is
sent.

## Origin

Based on the MLRws sample manager from
[`dessertplanet/MLRws-web`](https://github.com/dessertplanet/MLRws-web)
(commit `1cdc0d3`) by Dune Desormeaux, the author of the MLRws firmware,
licensed GPL-3.0. This version adds the track formats of MLRws Stereo.

## Running it locally

Web Serial needs a secure page: `http://localhost` counts, a `file://` page
does not. From this folder:

```
python3 -m http.server 8000
```

then open <http://localhost:8000/>.

## License

GPL-3.0, see `LICENSE`.
