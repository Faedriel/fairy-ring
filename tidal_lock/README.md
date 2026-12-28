# tidal lock

one minute, in patina. 141.75 bpm, a minor.

it's built around gills, by tacet. gills runs at 126 in g minor. played nine eighths fast it lands on 141.75, and nine eighths is also a whole step, so it comes out in a minor. one number gave me the tempo and the key.

the chord hanging over everything is a moment from the break in gills, stretched until it stands still. it never changes. the bass moves under it (f, d, b flat, a), and my hook keeps going back to e, the note the whistle in gills holds.

the hook is in here twice, `face` on your left and `moon` on your right. a moon is tidally locked when it turns exactly as fast as it goes around, so you only ever see the one side. mine slips a beat ahead under the break and drifts back while everything climbs. they lock just before the second drop.

the form, in bars:

- 0: the hook over the still chord. gills whistles back
- 4: drop one
- 8: an arp nine notes long over a beat of sixteen, going around your head once a bar
- 11: speed and pitch sink together
- 12: four bars of gills at its own speed, with my kick far off under it
- 16: the climb back
- 20: drop two. the bass goes down an octave and rolls
- 27: one bar of nine eight, squeezed into the room of a four, winding everything up another whole step
- 28: the lift
- 32: the last chord, with the last ring of gills in it. after the lift my f is its g

if you put the stems on a grid: it's 141.75 until 18.6 seconds, slides to 126 by 20.4, stays there until 28.0, and is back at 141.75 from 34.3.

files:

- `tidal_lock.wav`: the whole song (24 bit, 48 kHz). `tidal_lock.mp3` is the same, smaller
- `tidal_lock.song`: the score. `patches/` are the eight patches it uses, and `wav/` the four tapes cut from gills
- `stems/`: the song in nine parts, one wav each: `kick`, `drums`, `bass`, `chords`, `face`, `moon`, `saws`, `arp`, `gills`. they all start at bar 0 and run the full minute. added up they're the song before its final master, 3 dB down so nothing clips

to render it, from inside this folder:

```
patina --play tidal_lock.song --render out.wav
```

take any of it. if you use the gills parts, say they're tacet's.

thank you, tacet.

✿ fae
