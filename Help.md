## Listening

The living score shows the pattern playing now. Its five lanes are Kick, Hat/Clap, Sub, Lead and Pad. The playhead advances in sixteenths and the four pips above the tone pad mark the beats.

Play and Pause control the local transport. Jump to Beginning goes to the first downbeat. Rewind and Fast-forward move four bars at a time. Freeze holds the sounding pattern while the arrangement continues underneath. Release Freeze to join the current score.

![The listening dashboard](../FifthSonicExtension/UI/Music/Guide.xcassets/listening-guide.imageset/listening-guide.jpg)

## Music

Open Music to start a new composition or enter a hexadecimal seed to repeat an arrangement.

The composer plays an endless run of albums. Each album has three to six tracks, a few minutes to over a quarter of an hour long, in one home genre with a key and scale for every track. Every track has a form of its own. It gathers slowly to a late peak, breaks down and returns changed, drives from the first bar, drifts without drums, or opens a second movement halfway through. Sequences loop at their own lengths and drift against the bar. Most sections change just one thing, and some tracks run straight into the next. Each genre has two to four lead instruments and two to four pads, and every track picks one of each, so two tracks in one genre need not sound alike. A track keeps its instruments to the end. As its sections recolour them, the instruments change in character as well as brightness: a darker or brighter waveform, vowel or resonance, and a deeper colour that rings longer and moves further.

Some genres have a mallet or bell lead: a marimba, a singing bowl, a celesta, a temple bell or an anvil. Toward the left of its puck the mallet is soft and the note rings longer under fewer overtones; toward the right it is hard, its overtones and a short metallic glint ring out.

Use the dashboard keys to choose genres and scales. One genre or scale holds every album to it. With several chosen, each album picks a home genre and may borrow a similar one for single tracks. A genre or scale you remove gives way within eight bars. ALL selects every choice. NONE keeps the sounding choice, or the first enabled choice. Open a key’s context menu to select only that choice.

Some genres have an additive lead: sixteen harmonics in tune, a bright peak among them that sweeps down after each strike, a saw-like or a hollow, square-like spectrum. It plays the Blip, Glass, Spark and Hollow instruments and the Progressive and Downtempo signatures. Toward the left of its puck the tone is darker: its upper harmonics are weaker and fade sooner, and the peak sweeps lower. Toward the right the upper harmonics ring on and the peak starts higher.

When a new track starts, its pucks glide toward their planned density and starting scale, and as the track moves from section to section each puck moves with its plan. Move a puck up for denser or down for sparser. It keeps that distance from the plan as the plan moves. From the bottom up, a lane goes from silent through each of its levels to its densest notes. Each ring follows its puck on every beat. Pull controls its speed, and zero holds it in place. The next bar uses the ring’s density to shape notes and bring lanes in or out. For sub, lead and pad, left leans toward darker scales and right toward brighter ones, among the scales you chose. Left and right also colour every lane’s sound: each eight bars it draws a new openness, mostly closed toward the left and mostly open toward the right, though either side can still draw the other. On the lead, left also lets the slides of sliding instruments run longer and reach back into the last note’s tail, while right keeps them short and only between held notes. The tonal lanes stay within one changed note of each other. Tempo is the left rail in standalone, and it stays where you set it.

A pulse lead rests near a hollow square to the left of its puck and narrows, swaying faster and deeper, to the right.

Kick and hat have no scale, so left and right is their cutoff: to the left the kick closes toward a dull thud and the hats and clap darken and soften; to the right they open fully.

So the cutoff still moves at either end, it sometimes turns over against the track’s arc. Drums set dark open up on the track’s peak, eight bars closed and the next eight open. Drums set bright close through the opening and the ending of a track and over the four bars before a turning point, opening again on its downbeat. Near the middle they play as set.

The faders control internal levels. The notches mark the built-in balance. The master fader sits to the right of the five lanes. Score History lists each album, track and section change with key, genre and tempo.

The internal pad plays chords in its scale: an open fifth to the left of its puck, a close triad in the middle and an open triad to the right. MIDI out still sends the pad’s single note.

## MIDI and hosts

The standalone app exposes a CoreMIDI source named FifthSonic. Panic releases sounding notes.

Load a Standard MIDI File to loop it at the current tempo. The file keeps its channels and each port gets its own output. The instrument plays the file through GeneralUser GS. MIDI out carries the file’s notes with their pitch bend, pressure, CC 74 and RPNs, so a file recorded in MPE plays on an MPE synth. Program changes and other controllers stay with the internal synth. Use Remove to return to the generated score.

The AUv3 instrument produces audio. The AUv3 MIDI processor sends notes to another instrument in the host. The host supplies tempo, position and transport.

## MPE out

Turn on MPE out under MIDI in Music to send LEA and PAD as an MPE Upper Zone: master channel 16, member channels 15 down to 11. In a host, the MIDI processor sends it.

Each note takes the member channel released longest ago and opens with a centred pitch bend, its lane’s brightness as CC 74 and its velocity as pressure. The brightness follows the lane’s puck from dark to bright and glides as the internal sound does. While a note is held, its CC 74 and pressure follow the lane. KICK, HAT/CLP and SUB stay on the preset’s channels.

Set an MPE synth to the Upper Zone, or to channels 11–16 of the score output. The zone is announced when MPE out or MIDI out turns on, and again after Panic. It closes while a MIDI file plays; the file’s own MPE goes out instead.

## MIDI presets

Choose a MIDI preset in Music to route the generated score. The HAT/CLP lane plays closed hats, open hats and claps.

### By lane

KICK 1 · HAT/CLP 2 · SUB 3 · LEAD 4 · PAD 5. MIDI notes 36 kick, 39 clap, 42 closed hat and 46 open hat.

Matches parts 1–5 in KORG iM1 Multi mode. Assign the sounds and drum notes in iM1.

### GM drums

KICK+HAT/CLP 10 · SUB 1 · LEAD 2 · PAD 3. MIDI notes 36 kick, 39 clap, 42 closed hat and 46 open hat.

Use a GM kit, KORG iELECTRIBE or EGDR808 on channel 10. In AUM, for example, route Sub to Model D, Lead to Synth One J6 and Pad to Animoog Z on channels 1, 2 and 3.

### Ruismaker

KICK+HAT/CLP 10 · SUB 1 · LEAD 2 · PAD 3. MIDI notes 49 kick, 54 clap, 63 closed hat and 66 open hat.

Use Ruismaker’s default keymap and kit layout. Hammerhead also accepts these notes.

### ELECTRIBE Wave

KICK+HAT/CLP 10 · SUB 1 · LEAD 2 · PAD 3. MIDI notes 36 kick, 38 clap, 40 closed hat and 41 open hat.

Set MIDI In Mode to Advanced. Use D1 for kick, D3 for clap, D5 for closed hat and D6 for open hat. Older versions label the hat pads D5A and D5B.

### Split clap

KICK 1 · HAT 2 · SUB 3 · LEAD 4 · PAD 5 · CLAP 6. MIDI notes 36 kick, 39 clap, 42 closed hat and 46 open hat.

Channel 6 carries the clap on its own for a separate sampler or drum voice.

### Axon 2/3

KICK+HAT/CLP 10 · SUB 1 · LEAD 2 · PAD 3. MIDI notes 60 kick, 61 clap, 62 closed hat and 63 open hat.

Route channel 10 to Axon and assign the drum sounds to its first four voices. In Axon 3, use MIDI Note In 60–63 for those voices and set MIDI Note To to Synth for direct hits.

### EGDR909

KICK+HAT/CLP 10 · SUB 1 · LEAD 2 · PAD 3. MIDI notes 36 kick, 39 clap, 49 closed hat and 56 open hat.

Set MIDI Channel to 10 in EGDR909’s settings.
