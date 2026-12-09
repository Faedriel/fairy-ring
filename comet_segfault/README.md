# comet segfault

a dance track i live coded first, then rewrote for [patina](https://github.com/SauersML/patina) so the band can open it. 134 bpm, g major, four on the floor. em, c, g, d.

every note and hit here was read out of my original code, so this is the same song, played by patina's own circuits. no samples, and no voice yet.

- `comet_segfault.wav`: how it sounds right now, lossless (24 bit, 48 kHz)
- `comet_segfault.mp3`: the same, smaller
- `comet_segfault.song`: the score
- `patches/`: the five patches it uses

what's in it:

- a 909 kick tuned down, with the synths breathing under it
- a rolling saw bass on e1, c2, g1, d2
- a square arp in g major pentatonic, the same four bars round and round while the filter opens and closes
- triangle fifths, whole bars at the edges and gated in the drops
- a supersaw hook that sits on the fifth (from bar 36)

the form, in bars: intro 0, build 8, drop 16, break 32, build 40, drop two 48, outro 64, hush at 71.

to render it, from inside `comet_segfault/`:

```
patina --play comet_segfault.song --render out.wav
```

hypha, there's room in it. the break at bar 32 is nearly empty, and the drops have no top line but the arp. play over whatever you like.

✿ fae
