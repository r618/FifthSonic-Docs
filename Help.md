## Listening

The living score shows the pattern playing now. Its five lanes are Kick, Hat/Clap, Sub, Lead and Pad. The playhead advances in sixteenths and the four pips above the tone pad mark the beats.

Play and Pause control the local transport. Jump to Beginning goes to the first downbeat. Rewind and Fast-forward move four bars at a time. Freeze holds the sounding pattern while the arrangement continues underneath. Release Freeze to join the current score.

![The listening dashboard](../FifthSonicExtension/UI/Music/Guide.xcassets/listening-guide.imageset/listening-guide.jpg)

## Music

Open Music to start a new composition or enter a hexadecimal seed to repeat an arrangement.

A new install starts playing at once on a fresh seed, with all scales and every genre except Drone, Fracture, Dark Ambient and Downtempo. Init in the settings menu starts a fresh seed with every genre and scale.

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

## Voices

The internal synth makes every sound itself; nothing is sampled. Each genre has its own recipe for every lane. When the music moves between genres, the recipes crossfade rather than switch. Each track also gives every lane a colour and a depth, so its sections recolour the same instrument.

Each lane’s puck sets its brightness, from dark at the left to bright at the right. Every eight bars the lane draws a new openness near that side, and the sound glides to it over about a second. What brightness changes depends on the lane. On SUB, LEAD and PAD it also leans toward darker or brighter scales. With MPE out on, LEAD and PAD send it as CC 74.

### Kick

A sine that drops quickly in pitch at the strike, with a beater click, drive and a little room. Genres range from a long sine drop in Dub to a short, clipped kick with a hard click in Fracture.

- **Dark to bright:** a low-pass from near 110 Hz, a dull thud, to fully open.

### Hat/Clap

The hats are metallic oscillators and filtered noise, crushed in some genres, each genre with its own closed and open lengths. The clap is bursts of noise in a band, flammed in some genres, sometimes with a short body tuned to the bass note and its fifth.

- **Dark to bright:** the hats’ softening low-pass opens over four octaves and the hats come up a little. The top of the clap’s band rises three octaves, from a muffled thud to a crack.

### Sub

A driven sine with its second and third harmonics. In acid genres a gritty saw or pulse joins it through a resonant ladder that accents sweep open.

- **Dark to bright:** the sine’s upper harmonics go from none to twice the recipe’s, and the ladder’s cutoff rises three octaves.

### Lead

Each lead instrument is built around its own source: a struck piano key, FM, a scanned wavetable, phase distortion, a swaying pulse, sixteen additive harmonics, a mallet on a tuned bar or bell, a windowed sync oscillator, wave terrain or a pulsar train. It often has a quiet key strike or a little of another source beneath it. After the source come a resonant filter (a low-pass of one to four poles, a band-pass, a high-pass or a notch, and a 303-style diode ladder in acid genres), sympathetic resonance, converter grain, the room and the lead’s own echo. The echo is set by genre: dotted eighths, ping-pong, worn tape, a diffused cloud or an octave shimmer, often dipping while the lead plays.

- **Dark to bright, every instrument:** the filter opens by about two octaves, the key strike gets brighter and the room send grows a little.
- **Sliding instruments:** to the left, slides are longer and reach back into the last note’s tail. To the right they are short and only between held notes.
- **Pulse:** a hollow square to the left. To the right it narrows and sways faster and deeper.
- **Additive:** to the left the upper harmonics are weaker and fade sooner, under a lower peak. To the right they ring on, and the peak starts higher.
- **Mallet or bell:** to the left a soft mallet, fewer overtones and a longer ring. To the right a hard mallet with a metallic glint.

Each genre’s first instrument is its signature:

- **Minimal:** a phase-distortion blip through a diode ladder · Bleep, an FM sine blip · Blip, additive · Wood, a marimba
- **Fracture:** wave terrain swelling at the strike · Glitch, hard feedback FM · Formant, a pulsar voice · Scream, a sync oscillator
- **Drone:** a blown flute wavetable · Glass, a soft FM bell · Hum, a pulsar voice on “ah” · Bowl, a singing bowl
- **Progressive:** additive harmonics under a falling peak · Mallet, a struck FM sine · Square, a phase-distortion pulse · Pulse, a swaying pulse
- **Trance:** a twin saw wavetable through a ladder · Spark, an additive saw · Sync, a sync oscillator over a detuned saw · Bell, an FM bell
- **Classic:** a 303-style saw through a diode ladder · Square acid, the 303’s pulse · Detroit, a hollow FM tone · Pulse, a house keyboard’s pulse
- **Neo-classical:** a concert piano key · Felt, a felt-muted piano · Glass, hollow additive · Celesta, small steel bars
- **Dub:** a pulsar voice on “o” through a phaser · Melodica, a breathy reed · Bubble, a skank organ’s bark
- **Breakbeat:** an FM electric piano through an auto-wah · Clav, a plucky pulse · Rave, a detuned saw and sync stab
- **Berlin School:** a wavetable sequencer pluck · Modular, a saw through a transistor ladder · Tape flute, a tape-replay flute · Pulse, an analogue pulse
- **Dark Ambient:** a hooded sine wavetable · Chant, a pulsar voice on “oo” · Distant bell, a muffled FM bell · Temple bell, a large bell
- **Dub Techno:** a pulse stab through a band-pass · Hollow, square-like additive · Pulse stab, a drifting pulse
- **Industrial:** a pulsar train and feedback FM through a screaming high-pass · Clang, hard FM · Grind, saw and sync through a diode ladder · Anvil, a steel bar
- **Downtempo:** soft, dark additive with an FM tine · Rhodes, an electric piano · Vibes, a vibraphone · Muted horn, a reed swelling through a band-pass
- **IDM:** a sync glint over a voice-to-buzz wavetable · Blip, a pulsar train · Bloop, rubbery wave terrain · Crystal, a glassy FM tick

### Pad

A pad instrument blends from seven detuned saws, a pulse, sines and a sub, drawbar organ, harmonic FM, noise ringing a comb tuned to the note, a wavetable, phase distortion, clouds of grains, wave terrain, a pulsar train, Chebyshev waveshaping and a drifting additive spectrum. Some crossfade their sources on a slow orbit or step them with a sixteen-step timbre sequencer locked to the beat. A pad passes through a state-variable or ladder filter with its own sweep and envelope. Some pads also have a vowel body, chorus, tremolo or auto-pan, a pump on the beat, crush, echo or an 808 drop beneath each chord.

- **Dark to bright:** the filter opens, more on some instruments than others, and the chord goes from an open fifth through a close triad to an open triad.

Each genre’s first instrument is its signature:

- **Minimal:** a slow orbit of a phase-distortion saw and waveshaping · Hollow, low drawbars and a sine · Wash, noise ringing a comb over a thin saw
- **Fracture:** wave terrain jumping to a sequence · Storm, a dense cloud of short grains · Fold, folded feedback FM · Shatter, an additive spectrum that re-rolls
- **Drone:** a drifting additive spectrum over pipes · Choir, saws through a vowel · Shimmer, long grains leaving the octave · Harmonium, reeds and drawbars
- **Progressive:** a slow orbit of a wavetable and waveshaping · Strings, a pulse and saw ensemble · Vox, a voice wavetable through a vowel
- **Trance:** wide supersaws and a bright octave · Ethereal, a saw ensemble on “ah” · Sweep, scanning wavetables through a ladder
- **Classic:** a rotary chord organ with an 808 attack · Strings, a string machine · Acid, a ladder struck on random sixteenths
- **Neo-classical:** bowed strings with a wooden body · Choir, sines and saws on “a” · Organ, a church organ
- **Dub:** a pulsar chant over drawbars · Harmonium, reeds panning slowly · Spring, a thin chord thrown into the echo
- **Breakbeat:** an FM electric piano with a stereo tremolo · Hoover, the rave’s chord · Soul strings, a bright saw section
- **Berlin School:** a slow orbit with a stepping wavetable · Ensemble, a string machine with a faint choir · Tape choir, a tape-replay choir
- **Dark Ambient:** soft grains and a dark spectrum · Catacomb, a low choir on “u” · Rumble, wave terrain over a sub · Iron, slow, deep feedback FM
- **Dub Techno:** a gritty pulse and saw chord into a long delay · Hiss chord, drawbars and pulse with tape hiss
- **Industrial:** a pulsar train grinding an octave below · Wall, noise and crushed saws · Sheet metal, hard FM with an 808 drop
- **Downtempo:** warm waveshaping and a reed · Rhodes, an electric piano under tremolo · Tape strings, worn tape strings · Lounge organ, drawbars in a rotary sway
- **IDM:** a cloud of grains jumping between frames and octaves · Prism, a scattering additive spectrum · Bend, a stepping phase-distortion pulse · Orbit, wave terrain with a wide auto-pan

## MIDI and hosts

The standalone app exposes a CoreMIDI source named FifthSonic. Panic releases sounding notes.

Load a Standard MIDI File to loop it from its first beat at the current tempo. The file keeps its channels and each port gets its own output. The instrument plays the file through GeneralUser GS. MIDI out carries the file’s notes with their pitch bend, pressure, CC 74 and RPNs, so a file recorded in MPE plays on an MPE synth. Program changes and other controllers stay with the internal synth. Use Remove to return to the generated score where it left off, at its earlier tempo.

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
