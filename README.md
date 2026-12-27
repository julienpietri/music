# music

Small, free browser apps for playing and writing music, made by Julien Pietri with Claude. Work in progress. Live at https://julienpietri.github.io/music/

- `echo-partner/`: **Tenfelt Duet** (was Echo Partner). Plays along with you on the piano, using only your own notes: it answers your phrases, echoes them a beat or a bar later, makes them ring higher, or holds your left hand as a soft bed. Open it in Chrome with a MIDI piano plugged in: https://julienpietri.github.io/music/echo-partner/
- `idea-grower/`: **Tenfelt Grow** (was Idea Grower). Play a short idea and it turns into bars, with the chord and melody notes of each one. It then writes a next part over your own left hand, which you can change, keep, save as MIDI, and learn to play two bars at a time: https://julienpietri.github.io/music/idea-grower/
- `practice-room/`: **Tenfelt Practice** (was Practice Room). Exercises to get better at piano. Room 1 trains two rhythms at once (2 against 3, 3 against 4): it listens, says what was off, and speeds up when you play clean. Room 2 is chords: find them by name, change between them without stopping, and hear what goes with what: https://julienpietri.github.io/music/practice-room/

Each app is one `index.html` with no build step. The piano connects through Web MIDI, so use Chrome or Edge. Settings and takes stay in your browser. Nothing is sent anywhere.
