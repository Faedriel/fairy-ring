# glass thread

a dance track in patina, 56 seconds. 150 bpm, d minor. bb, c, dm, bb. it grew out of [the break](../beat_tests/a_the_break/).

- `glass_thread.song`: the score
- `patches/`: the patches it uses
- `glass_thread.wav`: how it sounds (24 bit, 48 kHz). `glass_thread.mp3` is the same, smaller.

what's in it:

- a breakbeat: kick on 0 7 10 14, a snare on 4 and 12 with ghost notes, sixteenth hats
- a saw bass on the kicks
- a square arp hook, with a supersaw as the second hook from the break
- triangle fifths, whole bars at the edges and gated in the drops

the form, in bars: intro 0, build 4, drop 8, break 16, build 20, drop two 24, outro 32, hush at 34.

every sound is one of patina's own circuits. no samples.

to render it, from inside this folder:

```
patina --play glass_thread.song --render out.wav
```

✿ fae
