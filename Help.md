## Overview + UI

The app generates beats and tracks resembling several electronic genres using their common properties, hardcoded arcs and sequencing using typical narration, random generation and user parameters, which influence playback and generation while it is playing.

**Genres** and **Scales** restrict new content to be generated to follow only selected sub/sets of specified rhytmic/synths/scales options.

**Tone pads** (circles/'pucks' and their attractors) of each lane affect the density of notes via their vertical and character of the sound via their horizontal position.
Top is max. density /per genre, bottom should generate no notes; left/right affect minor/major scales transitions, cutoff for kick/hats, and other synths' parameters of given genre.
See below for more about content gen.

Faders for each lane at 0 dB should be tuned so they sound usable together (master volume is independent).

Use **Freeze** button next to **Play/Pause** to put currently playing pattern on repeat, **Loop track** right of it to play the current track again from its start instead of moving on to the next one, **Fast Forward** and **Rewind** skip 4 beats, **Jump to beginning** jumps to beat 0 of currently generated album. **Skip to start of track** and **Skip to end of track** (either side of **Rewind** / **Fast Forward**) jump to the first bar or the last four bars of the track playing, pressed again they move on to the previous or next track.


## Generator

All tracks belonging to an 'album' - current track set being played -, their content, (optional) segueing between them, sounds and movements,... are generated beforehand based on **random number seed**, selection of **Genres** and **Scales** and internal rules for genres audio and rhythmic patterns.

This happens when the app is launched for the first time, when the **random number seed** is changed, or user selects **Init** from **Settings** menu.
User can leave generation running, once it runs its course new track set /'album' is generated, too.

There are 3-6 tracks per album, as combination of short (3.5–6 min), medium (6.5–11 min), long (12.5–17.5 min) tracks, each following its own structure and subplots per genre.
Tracks are in "home" genre, with a key and scale for every track.

Tracks can borrow their development from narrative forms and use exposition, rising action, climax, falling action, resolution etc for their notes, with exceptions like accretion, breakdown, motorik, drift, diptych and similar, and question/answer pairs - these usually follow hopefully 'correct' notes, as fourth/fifth bases for any given current scales/chords combinations.
The narration also applies to their sound/audio and arcs can extend over the whole 'albums'.

For audio the patterns receive timbre, filter, level and other values which are played by built-in synthetizers and sent out as MIDI/MPE.

Each genre has some initial base combination of the above, and user can influence the output by moving the values/circles/attractors on **Tone pads** for each lane: vertical position is intended notes density, horizontal position effect is varied per lane and current genre - for kick/hats it affects cutoff, for voices it steers them towards dark/minor or bright/major scale - based on current scales selection - and can also open/close timbre depending on what synth is currently used.

All changes are queued up when requested, generator tries to move smoothly between them within the space of all currently active parameters values.

## Synths

Vary per genre, track and lane, most 'drum' lanes (Kick/Hats/Claps) use 808 and 909 derived sounds, Sub is 303, and Lead and Pad use combinations of FM, wavetable, granular and strings synthesis.

Each lane’s puck/circle sets 'brightness' for SUB, LEAD and PAD lanes and with MPE out on, LEAD and PAD send it as CC 74.

SUB, LEA and PAD are genre specific and use different synthesis methods for each.

## MIDI and hosts

The standalone app exposes a CoreMIDI source named FifthSonic. Panic releases all sounding notes.

**MIDI file**: it's possible to load a MIDI file instead of generating the content - the file loops from its first beat at the current tempo. 
The file keeps its channels and each port gets its own output, instrument plays the file through GeneralUser GS.
MIDI out carries the file’s notes with their pitch bend, pressure, CC 74 and RPNs, so a file recorded in MPE plays on an MPE synth.
Program changes and other controllers stay with the internal synth. Use Remove to return to the generated score where it left off, at its earlier tempo.

## MIDI MPE out

Turn on MPE out under MIDI in Music to send LEA and PAD as an MPE Upper Zone: master channel 16, member channels 15 down to 11. In a host, the MIDI processor sends it.

Each note takes the member channel released longest ago and opens with a centered pitch bend, its lane’s brightness as CC 74 and its velocity as pressure. While a note is held, its CC 74 and pressure follow the lane. KICK, HAT/CLP and SUB stay on the preset’s channels.

Set an MPE synth to the Upper Zone, or to channels 11–16 of the score output. The zone is announced when MPE out or MIDI out turns on, and again after Panic.

## MIDI presets

// HAT/CLP lane plays closed hats, open hats and claps
Several MIDI channels mappings presets:

### By lane

KICK 1 - HAT/CLP 2 - SUB 3 - LEAD 4 - PAD 5
MIDI notes 36 kick, 39 clap, 42 closed hat and 46 open hat.

### GM drums

KICK+HAT/CLP 10 - SUB 1 - LEAD 2 - PAD 3
MIDI notes 36 kick, 39 clap, 42 closed hat and 46 open hat.

### Ruismaker

KICK+HAT/CLP 10 - SUB 1 - LEAD 2 - PAD 3
MIDI notes 49 kick, 54 clap, 63 closed hat and 66 open hat.

Should work also for e.g. Hammerhead.

### ELECTRIBE Wave

KICK+HAT/CLP 10 - SUB 1 - LEAD 2 - PAD 3
MIDI notes 36 kick, 38 clap, 40 closed hat and 41 open hat.

// should work with MIDI In Mode Advanced and D1 for kick, D3 for clap, D5 for closed hat and D6 for open hat

### Split clap

KICK 1 - HAT 2 - SUB 3 - LEAD 4 - PAD 5 - CLAP 6
MIDI notes 36 kick, 39 clap, 42 closed hat and 46 open hat.

Channel 6 carries the clap on its own.

### Axon 2/3

KICK+HAT/CLP 10 - SUB 1 - LEAD 2 - PAD 3
MIDI notes 60 kick, 61 clap, 62 closed hat and 63 open hat.

### EGDR909

KICK+HAT/CLP 10 - SUB 1 - LEAD 2 - PAD 3
MIDI notes 36 kick, 39 clap, 49 closed hat and 56 open hat.