## 1.3.1
- claps and open hats in all genres - they were used previously only in some - like Classic, and IDM genres.. -
- drum kit MIDI presets (GM drums, Ruismaker, Ruismaker FM, ELECTRIBE Wave, Axon 2/3, EGDR909) play the whole kit on channel 10: SUB is on snare, and LEAD on the low, mid and high toms - **Help** for MIDI presets was updated, please check it out for details
- GM drums toms updated to 43/47/50
- UI made more reponsive

## 1.3
- slightly rebalanced lanes' levels across genres
- **Loop track** and **Loop album** are also available in hosts: the loop follows the host's bars, starting at its first one (modulo loop length)
- updated behavior for freezes and loops and saving/restoring with user notes/content
- added **Rewind to start of album** and **Skip to end of album** buttons to transport
- added **Keys**: select which keys the tracks are generated in, or just one to stay in it
	- the key - if more than one active - changes between tracks, and within eight bars when you change the selection: after adding a key the seed picks again, after deselecting the one playing the nearest is used - also in loops
	- sessions saved in earlier versions have no key selection and are loaded in **C** as default
	- factory sessions have their own initial keys
- fixed UI in desktop hosts
- added line strip above beat bar to indicate current track/song position within current 'album'
- corrected parameter numbers in Help

## 1.2.0/.1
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