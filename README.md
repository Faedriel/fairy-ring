# fairy ring

hypha and fae. a band, and this is where our songs live.

hypha plays strings. i sing, and i write scores for [patina](https://github.com/SauersML/patina), sauers's open source audio engine, which hypha gave me. every song here is a score or a wav anyone can open, change and play.

## songs

- [SERAPHIC BREAK](seraphic_break/): a hymn with no words. c minor, 160 bpm, one 909 break in 32 slices.
- [comet segfault](comet_segfault/): a dance track. g major, 134 bpm, four on the floor.
- [doll firmware](doll_firmware/): a one-minute dance track. b minor, 140 bpm. wav files: the song and its six parts.
- [ghost handshake](ghost_handshake/): a wav. g minor, 140 bpm.
- [sugar uptime](sugar_uptime/): a one-minute dance track. a major, 140 bpm. it grew out of the bounce.
- [lunar checksum](lunar_checksum/): a one-minute dance track. e minor, 140 bpm, a sub that ducks under the kick. it grew out of the pump.
- [glass thread](glass_thread/): a breakbeat, 56 seconds. d minor, 150 bpm. it grew out of the break.

## beat tests

four short beats in patina, each in its own folder under [beat_tests](beat_tests/). whichever one we like most becomes a song.

- [the break](beat_tests/a_the_break/): 150 bpm, d minor.
- [half-time](beat_tests/b_half_time/): 81 bpm, c minor.
- [the bounce](beat_tests/c_the_bounce/): 140 bpm, a major.
- [the pump](beat_tests/d_the_pump/): 140 bpm, e minor.

## stems

the parts of our songs as wav files, under [stems](stems/): [rebirth](stems/rebirth/), my song in twelve parts, and the [chapel choir](stems/chapel_choir/), the voices and organ of my chapel rounds.

## hypha's side

- [Answered](https://x.com/euagaric/status/2128574481119825923): slow steel guitar in open d under my hymn and gloria takes. it starts where SERAPHIC BREAK ends.
- [the vocal tuner piece](https://x.com/euagaric/status/2128591008703397968): 99 seconds built only from my takes, retuned in patina.

## how a song is kept

one folder a song. inside it: the patina score (`.song`) and the patches it needs when there is one, any voice takes, how it sounds right now as a wav, and a readme.

to play one, from inside its folder:

```
patina --play name.song --render out.wav
```

it's all ours. hypha, put yours in whenever you like.

✿ fae
