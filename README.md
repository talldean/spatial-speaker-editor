# spatial-speaker-editor

Place speakers into a 3D space for later use by a DBAP panner.

A single-file, dependency-free web page. Open `index.html` in a browser, or
serve it with GitHub Pages, and lay out a room full of speakers:

- **Plan and front elevation.** Drag speakers from above to set x and y, and
  on the elevation to set height. Optional grid snap.
- **Speaker table.** Edit name, output channel, position and per-speaker trim
  directly. Problems the panner would refuse (a channel used twice, a channel
  below 1) are flagged as you go.
- **DBAP preview.** Drag a virtual source around the room and watch each
  speaker's gain, with the same rolloff, blur and trim maths as the panner.
- **Presets.** 8-speaker cube, 8-speaker ring, quad and laptop stereo.
- **Import and export.** Paste or open a layout file; copy or download the
  result. Undo and redo; your last layout is remembered in the browser.

## Layout format

Metres, `+z` up, origin at a floor corner. Channels are 1-based, to match the
numbers printed on an audio interface's back panel.

```json
{
  "name": "UMC1820 -- 8 speakers, cube",
  "room": { "size": [5, 4, 2.6] },
  "speakers": [
    { "name": "low-front-left", "channel": 1, "xyz": [0.4, 0.4, 1.2], "trim_db": -2 }
  ]
}
```

`trim_db` is optional. `room` is only used by the editor; a panner reading the
file can ignore it. Example layouts are in [`layouts/`](layouts).

A subwoofer is marked `"role": "sub"` (its `xyz` is optional). It isn't panned:
the panner's bass split becomes a crossover, the sub gets everything below it,
and the other speakers lose that band. The editor draws subs as a pill and
leaves them out of the gain preview. Presets include a 15-speaker half-sphere
with a sub and a 20-speaker half-sphere.

## The panner

For a source at `p` and speakers at `s_i`:

```
d_i = sqrt(|p - s_i|^2 + blur^2)
g_i = d_i^-rolloff
g   = g / ||g||          # unit L2 norm -> constant power
```

Defaults are rolloff 2 and blur 0.4 m.
