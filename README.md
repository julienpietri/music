# music

Small, free browser apps for playing and writing music, made by Julien Pietri with Claude. Work in progress. Live at https://julienpietri.github.io/music/

- `echo-partner/`: **Echo Partner.** Plays along with you on the piano, using only your own notes: it answers your phrases, echoes them a beat or a bar later, makes them ring higher, or holds your left hand as a soft bed. Open it in Chrome with a MIDI piano plugged in: https://julienpietri.github.io/music/echo-partner/
- `idea-grower/`: **Idea Grower.** Play a short idea and it turns into bars, with the chord and melody notes of each one. It then writes a next part over your own left hand, which you can change, keep and save as MIDI: https://julienpietri.github.io/music/idea-grower/
- `second-time/`: **Second Time.** Practise making your own tune evolve, one move at a time. Record a tune, hear a move on another waltz, then try it on yours and play both in one go: https://julienpietri.github.io/music/second-time/

Each app is one `index.html` with no build step. The piano connects through Web MIDI, so use Chrome or Edge. Settings and takes stay in your browser. Nothing is sent anywhere.
