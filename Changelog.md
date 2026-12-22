## 1.3
- **Keys**: select which keys the tracks are generated in, or just one to stay in it; the key playing now is lit
- the key changes between tracks: an added key can come in from the next one, deselecting the key playing now moves to the nearest selected within eight bars
- **Loop track** stays in its key, **Loop album** starts again with the keys selected now - the same in the app and in hosts
- sessions saved in earlier versions have no key selection and are loaded in **C** - select other keys and save the session again to change it
- factory sessions have their own keys
- fixed parameter numbers in Help
- slightly rebalanced/+normalized lanes' levels across genres
- **Loop track** and **Loop album** in hosts: the loop follows the host's bars, starting at its first one (modulo loop length)
- fixed UI in desktop hosts

## 1.2
- **User notes**: notes can be added/removed to/from score by tapping on its cells - they follow lane's current character/synth, adjust pitch/character by draggin up/down - please see **Help** for more
- added **Loop album** button to transport
- added AU parameters section to Help
- improved sessions autosave, loading & AU <-> host sessions sharing
- additional Nocturne color theme

## 1.1
- fixed performance (UI is less flashy, but works better)
- added 'rewind to beginning' / 'fast forward to end' for current track and 'loop track' buttons to transport

## 1.0
- Standalone generative audio engine with the score, tone field, fader mixer, and genre and scale keys.
- MIDI out, MIDI file playback, AUv3 instrument and MIDI processor.
- Music settings, score history, color themes.
- MPE out: LEA and PAD as an MPE Upper Zone, each note with its lane’s brightness as CC 74 and its pressure.
- MIDI files send their pitch bend, pressure, CC 74 and RPNs to MIDI out, so files recorded in MPE play on MPE synths.
- suppors portrait and landscape (iPhone Duo compatible)