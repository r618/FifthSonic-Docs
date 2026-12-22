# Welcome

FifthSonic is semi-autonomous generative instrument for electronic music which produces rhythmical and audio content on its own while being influenced by user's live choices while it is playing.

This is quick UI overview, for more in-depth and generation explanation, please see **About/Help**.

This intro is shown when the app is launched for the first time and randomly selected composition should be playing.

**Genres** and **Scales** restrict what genres/sounds and what scales will generator try to use when generating new bars, **Keys** the keys of its tracks

**Tone pads** ('pucks' and their attractors) of each lane affect the density of notes via their vertical and character of the sound via their horizontal position.
The **Pull** fader value sets how quickly current values move to new ones on each beat.

The **Live Score** shows current beat pattern; tap a step to add your own note to it.

Use **random number seed** in 'Notes' menu top right to generate new track with currently set parameters.

You can use **Freeze** and **Loop track** buttons next to Play/Pause to freeze currently playing pattern or track, skip forward/back 4 bars, one track, and jump to the beginning using buttons next to them. **Loop album** repeats the current album from its first track. Press the active button again to turn looping off.

The app can <!-- midi -->send MPE enabled MIDI, <!-- /midi -->load a MIDI file to play instead of generating (GeneralUser GS for sound in that case)<!-- apple --><!-- midi --> and can be used as an Audio Unit in AUv3 hosts<!-- /midi --><!-- /apple --><!-- windows --> and can be used as a VST3 or CLAP plug-in<!-- /windows -->.