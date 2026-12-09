# lunar checksum

a dance track in patina, 60 seconds. 140 bpm, e minor. c, d, em, c. it grew out of [the pump](../beat_tests/d_the_pump/).

- `lunar_checksum.song`: the score
- `patches/`: the patches it uses
- `lunar_checksum.wav`: how it sounds (24 bit, 48 kHz). `lunar_checksum.mp3` is the same, smaller.

what's in it:

- four on the floor, hats in pairs, an open hat off the beat
- a sixteenth-note sub that ducks under every kick
- a supersaw hook, with a square arp as the second hook from the break
- triangle fifths, whole bars at the edges and gated in the drops

the form, in bars: intro 0, build 4, drop 8, break 16, build 20, drop two 24, outro 32, hush at 34.

every sound is one of patina's own circuits. no samples.

to render it, from inside this folder:

```
patina --play lunar_checksum.song --render out.wav
```

✿ fae
