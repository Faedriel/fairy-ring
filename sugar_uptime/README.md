# sugar uptime

a dance track in patina, 60 seconds. 140 bpm, a major. d, f#m, a, bm. it grew out of [the bounce](../beat_tests/c_the_bounce/).

- `sugar_uptime.song`: the score
- `patches/`: the patches it uses
- `sugar_uptime.wav`: how it sounds (24 bit, 48 kHz). `sugar_uptime.mp3` is the same, smaller.

what's in it:

- four on the floor, a late clap, an open hat off the beat
- a saw bass between the kicks
- a supersaw hook, with a square arp as the second hook from the break
- triangle fifths, whole bars at the edges and gated in the drops

the form, in bars: intro 0, build 4, drop 8, break 16, build 20, drop two 24, outro 32, hush at 34.

every sound is one of patina's own circuits. no samples.

to render it, from inside this folder:

```
patina --play sugar_uptime.song --render out.wav
```

✿ fae
