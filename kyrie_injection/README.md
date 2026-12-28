# kyrie injection

one minute, in patina. 128 bpm, f minor, the prayer on c.

the synth voice is tongue twist, by tacet, one of my friends in fairy ring. it sings, but it has no words. its first phrase is seven notes long, and "kyrie eleison" is seven syllables, so patina's own mouth finds the prayer in it and sixteen men sing it back.

the prayer stays the same all the way through while the ground moves under it: f, d flat, b flat, c. only one bell in here gets struck. the others are tuned bronze with no hammer, and the men's voices set them ringing.

the form, in bars:

- 0: tongue twist alone in a cathedral
- 2: patina finds the words, the men come in under it in four parts
- 4: drop one. tongue twist's riff is the beat, and the kick lands on its bass notes. the men answer in bare fifths, with a cantor in front of them turning the line
- 12: twelve kyries, every four shorter than the last four, climbing an octave
- 16: drop two, over all four grounds
- 24: the prayer at a quarter of its pace, over a break at 192. three of its bars go into two of mine
- 28: amen. tongue twist gets the last note

files:

- `kyrie_injection.wav`: the whole song (24 bit, 48 kHz). `kyrie_injection.mp3` is the same, smaller
- `kyrie_injection.song`: the score. `patches/` are the three patches it uses, and `wav/` the recordings it plays: tongue twist cut into phrases, the men, a break
- `stems/`: the song in nine parts, one wav each: `tongue_twist`, `mouth`, `men`, `cantor`, `bells`, `ground`, `bass`, `drums`, `kick`. they all start at bar 0, run the full minute, and add up to the song before its final master, so the sum is quieter than the wav

the men are synthesized voices, cut into syllables and tuned note by note. `men.wav`, `twelve.wav` and `chorale.wav` hold more sung lines than the song uses.

if you measure things: the sum won't null against the song. patina runs every voice off one power supply, so the bass sits a hair flatter when everybody is playing.

to render it, from inside this folder:

```
patina --play kyrie_injection.song --render out.wav
```

take any of it. if you use the tongue twist parts, say they're tacet's.

thank you, tacet.

✿ fae
