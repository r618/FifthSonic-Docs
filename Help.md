## Overview + UI

The app generates beats and tracks resembling several electronic genres using their common properties, hardcoded arcs and sequencing using typical narration, random generation and user parameters, which influence playback and generation while it is playing.

**Genres** and **Scales** restrict new content to be generated to follow only selected sub/sets of specified rhytmic/synths/scales options.

**Keys** does the same for the key (tonic) of the tracks: each track takes one of the selected keys and all lanes share it, while major or minor comes from **Scales** (e.g. C minor is C in Keys and Natural minor in Scales)

- the key changes between tracks, mostly by a fourth or a fifth, or stays the same
- when you select another key, the random number seed picks the track's key again from the selected ones within eight bars - it can be the same one
- when you deselect the key playing now, the music moves to the nearest selected one within eight bars
- works the same with **Loop track** and **Loop album**
- sessions saved before Keys was added are loaded in C as default

**Tone pads** (circles/'pucks' and their attractors) of each lane affect the density of notes via their vertical and character of the sound via their horizontal position.
Top is max. density /per genre, bottom should generate no notes; left/right affect minor/major scales transitions, cutoff for kick/hats, and other synths' parameters of given genre.
See below for more about content gen.

Faders for each lane at 0 dB should be tuned so they sound usable together (master volume is independent).

Use **Freeze** button next to **Play/Pause** to put currently playing pattern on repeat,
**Loop track** right of it to play the current track again from its start instead of moving on to the next one,
**Loop album** repeats the current album from its first track. Press the active button again to turn looping off.

The middle skip buttons: **Fast Forward** and **Rewind** skip 4 bars,
**Rewind to start of track** and **Skip to end of track** (either side of **Rewind** / **Fast Forward**) jump to the first bar or the last four bars of the track playing.
**Rewind to start of album** and **Skip to end of album** (either side of those) jump to the first bar or the last four bars of the album playing.
Pressed within that first bar skips to the previous track or album, pressed within those last four bars skips to the end of the next one.
**Jump to beginning** jumps to beat 0, the very start of the session (also from a later album).

<!-- midi -->
In a host, **Freeze**, **Loop track** and **Loop album** are available and the host's transport does the rest. The loop starts at the host's first bar and repeats from there, rewinding the host to its beginning always plays the looped track or album from its start. Turning a loop on or off can therefore move the music to another bar at the next downbeat. Host automation stays on the host's timeline and does not repeat with the loop.
<!-- /midi -->

## Generator

All tracks belonging to an 'album' - current track set being played -, their content, (optional) segueing between them, sounds and movements,... are generated beforehand based on **random number seed**, selection of **Genres**, **Scales** and **Keys** and internal rules for genres audio and rhythmic patterns.

This happens when the app is launched for the first time, when the **random number seed** is changed, or user selects **Init** from **Settings** menu.
User can leave generation running, once it runs its course new track set /'album' is generated, too.

There are 3-6 tracks per album, as combination of short (3.5–6 min), medium (6.5–11 min), long (12.5–17.5 min) tracks, each following its own structure and subplots per genre.
Tracks are in "home" genre, with a key and scale for every track.

Tracks can borrow their development from narrative forms and use exposition, rising action, climax, falling action, resolution etc for their notes, with exceptions like accretion, breakdown, motorik, drift, diptych and similar, and question/answer pairs - these usually follow hopefully 'correct' notes, as fourth/fifth bases for any given current scales/chords combinations.
The narration also applies to their sound/audio and arcs can extend over the whole 'albums'.

For audio the patterns receive timbre, filter, level and other values which are played by built-in synthetizers<!-- midi --> and sent out as MIDI/MPE<!-- /midi -->.

Each genre has some initial base combination of the above, and user can influence the output by moving the values/circles/attractors on **Tone pads** for each lane: vertical position is intended notes density, horizontal position effect is varied per lane and current genre - for kick/hats it affects cutoff, for voices it steers them towards dark/minor or bright/major scale - based on current scales selection - and can also open/close timbre depending on what synth is currently used.

All changes are queued up when requested, generator tries to move smoothly between them within the space of all currently active parameters values.


## User notes

You can add your own notes to the score: tap/click a step on any lane to place a note, tap/click it again to remove it.
Placed note shows immediately as an outline, but start playing only on next bar pass; removal works the same way.
You can drag up and down over the placed note to change its pitch / character - see below.
Your custom added notes stay in the pattern until you remove them, or next track is reached where they are removed automatically.

The generator itself doesn't know about your notes - it keeps composing exactly as it would without them, your notes are just played on top of it. If you add a note at the same step as where the generator placed one, your plays instead.

Pitch is not fixed: SUB, LEA and PAD notes are counted in steps of the lane's current scale, up from the root of the chord playing. Tap places the root, dragging up moves it to the next notes of the scale (third, fifth, ... up to two octaves), dragging down goes below the root (down to an octave). When the generator moves to another chord or scale your notes move with it, so they stay in key.
The line inside the outline shows how high the note is.

KICK has one sound, dragging does nothing.
HAT/CLP has three sounds on one line: tap places a closed hat, drag up one step for a clap, two steps for an open hat; drag back down to return. Only one of them can sound on a step.

Your notes take the lane's level, timbre and filter of the bar they play in, including the tone pads and faders, and still play (a bit quieter) when the lane itself is silent.

Notes stay for the current track: they keep playing through **Loop track** and while **Freeze** is on, and are removed when the next track starts (also by skipping to another track or changing the **random number seed**). They are saved with the session.
<!-- midi -->Your notes are part of the score, so MIDI out sends them too, on the lane's channel and notes of the MIDI preset.
<!-- /midi -->Right click (or long press) a lane's name to clear that lane's notes or all of them.


## Synths

Vary per genre, track and lane, most 'drum' lanes (Kick/Hats/Claps) use 808 and 909 derived sounds, Sub is 303, and Lead and Pad use combinations of FM, wavetable, granular and strings synthesis.

Each lane’s puck/circle sets 'brightness' for SUB, LEAD and PAD lanes<!-- midi --> and with MPE out on, LEAD and PAD send it as CC 74<!-- /midi -->.

SUB, LEA and PAD are genre specific and use different synthesis methods for each.

## MIDI<!-- midi --> and hosts<!-- /midi -->

<!-- midi --><!-- apple -->The standalone app exposes a CoreMIDI source named FifthSonic. <!-- /apple --><!-- windows -->The VST3 and CLAP plug-ins send MIDI to the DAW. The standalone player sends it to the output device chosen under MIDI in Music, with a device for each port of a MIDI file that has several; to reach another app, choose a virtual MIDI port. <!-- /windows --><!-- /midi -->Panic releases all sounding notes.

**MIDI file**: it's possible to load a MIDI file instead of generating the content - the file loops from its first beat at the current tempo. 
The file keeps its channels<!-- midi --> and each port gets its own output<!-- /midi -->, instrument plays the file through GeneralUser GS.
<!-- midi -->MIDI out carries the file’s notes with their pitch bend, pressure, CC 74 and RPNs, so a file recorded in MPE plays on an MPE synth.
<!-- /midi -->Program changes and <!-- midi -->other <!-- /midi -->controllers stay with the internal synth. Use Remove to return to the generated score where it left off, at its earlier tempo.

<!-- midi --><!-- apple -->
## Host parameters

The Audio Units (instrument and MIDI processor) expose these parameters to the host, for automation, host LFOs and modulators, and MIDI CC through the host's own MIDI mapping. FifthSonic itself reads no CCs other than All Sound Off (120) and All Notes Off (123).

### Continuous - good for LFOs and CC

| # | Name | Range | Default |
|---|---|---|---|
| 0 | Output Gain | 0–1 | 1 |
| 1 | Local Tempo | 40–220 BPM | 120 |
| 7 | Influence | 0–1 | 0.65 |
| 9–13 | Kick, Hat/Clap, Sub, Lead, Pad Level | 0–2 (off to +6 dB) | 1 |
| 16–20 | Kick … Pad Darkness | 0–1 (1 is left, dark) | 0.75 |
| 21–25 | Kick … Pad Density | 0–1 (1 is top, densest) | 0.3 |

### Switches

| # | Name | Default |
|---|---|---|
| 2 | Run | on |
| 3 | Internal Sound | on |
| 5 | Follow Host | on |
| 15 | MIDI Out | on |
| 26 | MPE Out | off |

### Selectors

| # | Name | Values |
|---|---|---|
| 4 | Genres | bitmask of the selected genres, 0–32767 |
| 6 | Scales | bitmask of the selected scales, 0–1023 |
| 14 | MIDI Channels | the MIDI presets below, 0–7 |
| 27 | Keys | bitmask of the selected keys, 0–4095: C is 1, C♯ 2, D 4 … B 2048 |
<!-- /apple --><!-- /midi -->

<!-- midi -->
## MIDI MPE out

Turn on <!-- apple -->MPE out<!-- /apple --><!-- windows -->MIDI output and MPE<!-- /windows --> under MIDI in Music to send LEA and PAD as an MPE Upper Zone: master channel 16, member channels 15 down to 11.<!-- apple --> In a host, the MIDI processor sends it.<!-- /apple -->

Each note takes the member channel released longest ago and opens with a centered pitch bend, its lane’s brightness as CC 74 and its velocity as pressure. While a note is held, its CC 74 and pressure follow the lane. KICK, HAT/CLP and SUB stay on the preset’s channels.

Set an MPE synth to the Upper Zone, or to channels 11–16 of the score output. The zone is announced when MPE out or MIDI out turns on, and again after Panic.

## MIDI presets

FifthSonic sends the notes you see on the score, nothing more: one MIDI note for each.<!-- apple --> The preset decides which channel and note number they use, so pick the one that matches the app or synth you want to play.<!-- /apple --><!-- windows --> Each lane has its own channel:<!-- /windows -->

### By lane

<!-- apple -->For synths. Each lane has its own channel:

<!-- /apple -->KICK 1 - HAT/CLP 2 - SUB 3 - LEAD 4 - PAD 5
Kick is note 36, clap 39, closed hat 42 and open hat 46. SUB, LEAD and PAD play their own pitches.
<!-- apple -->
### Split clap

Same as By lane, but the clap gets channel 6 for itself.

### Drum kits

For drum machines. All drums go to channel 10, PAD goes to channel 3.

The score has no snare or toms, so SUB plays the snare and LEAD plays the toms. LEAD’s note picks the tom: C to D♯ is low, E to G is mid, G♯ to B is high.

These are the notes each preset sends:

| Preset | Kick / snare / clap | Hat closed / open | Tom low / mid / high |
|---|---|---|---|
| GM drums | 36 / 38 / 39 | 42 / 46 | 45 / 48 / 50 |
| Ruismaker | 49 / 51 / 54 | 63 / 66 | 56 / 58 / 61 |
| Ruismaker FM | 49 / 51 / 54 | 61 / 61 | 56 / 58 / 58 |
| ELECTRIBE Wave | 36 / 37 / 38 | 40 / 41 | 39 / 42 / 43 |
| Axon 2/3 | 60 / 64 / 61 | 62 / 63 | 65 / 66 / 66 |
| EGDR909 | 36 / 38 / 39 | 49 / 56 | 43 / 47 / 50 |

Good to know:

- **Ruismaker** and **Ruismaker FM**: turn GM Keymap off. FM has only six drums, so both hats play its one hi-hat.
- **Multiout** versions: every drum has its own audio output. If you hear only the kick, connect the other outputs in your host, or use the version without Multiout.
- **Hammerhead**: use the Ruismaker preset.
- **ELECTRIBE Wave**: set MIDI In Mode to Advanced.
- **EGDR909**: set its MIDI channel to 10.
- No toms? Turn MPE out off, it sends LEAD to other channels.
- Drone has no kick, all other genres can play every drum.
<!-- /apple --><!-- /midi -->
