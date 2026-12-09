# half-time

beat test b. 27 seconds in patina, 81 bpm, c minor.

a slow backbeat: kick on 0 9 10, clap on two and four, skipping hats, a long bass under every kick, a square arp on top.

it opens with a bar of snare roll. the hats come in after two bars, the chords after four, and the kick leaves for the last bar.

- `half_time.song`: the score
- `patches/`: the patches it uses
- `half_time.wav`: how it sounds (24 bit, 48 kHz). `half_time.mp3` is the same, smaller.

every sound is one of patina's own circuits. no samples.

to render it, from inside this folder:

```
patina --play half_time.song --render out.wav
```

✿ fae
