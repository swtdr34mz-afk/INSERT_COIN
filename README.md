# INSERT COIN

A firmware for the M-VAVE FM-1 by **swtdr34mz**: the chiptune sibling of
[CHORD RUN](https://github.com/swtdr34mz-afk/CHORD_RUN), based on [Blop / OSR-1](https://github.com/OSR-Experiment/OSR-1)
by Obsimo (OSR Records). Built on [fm1-base](https://github.com/charlesvestal/fm1-base) and
[felucca-bsp](https://github.com/hugelton/felucca-bsp).

Play the chords of a video game tune with one finger and a melody over them, with chip sounds and Game Boy drums, build
your own drum grooves, loop 8 bars of chords to jam over, while an early-80s arcade shooter plays along: your ship
fires on every key you play.

**Play it in the browser:** https://swtdr34mz-afk.github.io/INSERT_COIN/emu/ (the same firmware, built for the browser).

![INSERT COIN](site/img/screen-main.png) ![DRUM STUDIO](site/img/screen-studio.png)

## What it does

- **Sets:** 10 levels, each a chord progression in the style of a famous video game tune, under a name of its own:
  toxic plant, hero field, block drop, robot fortress, magma rush, night castle, coast drive, alien caves,
  dream greens, star road. A set's chords sit on the **black keys** (left to right). Each set brings its own sound, chord
  rhythm, scale, tempo, bass riff, drum groove and effects; three of them the chip arpeggio.
- **Melody:** the **white keys** follow the chord: FOLLOW SMART (MELODY page, the start) keeps each key on its note of
  the set's scale and moves it a semitone where the chord asks (to the chord's note), so a chord change never makes the
  melody jump (a held note moves with it); FOLLOW ROOT puts the chord's root on the leftmost key. Each set has its own
  scale (minor, mixolydian, harmonic minor, phrygian, major, major pentatonic). ASSIST (MELODY 2) lights up the chord's
  notes, or GUIDE: a melody that lights up key by key (BLOCK DROP: Korobeiniki, the folk song the falling-blocks game made famous).
- **Sounds:** 17 chip sounds: pulse waves (12.5, 25 and 50 %), a sweeping PWM, a handheld's 4-bit wave channel, the 8-bit
  consoles' stepped triangle, a home computer's stepped saw through its filter, a laser lead, a coin blip, a crushed pad,
  and the 16-bit consoles' FM (brass, bell, e-piano, strings). The bass has the chip TRIANGLE and PULSE too.
- **Chip arpeggio:** ARP's rates FAST and CHIP play a chord as one fast arpeggio (30 or 60 notes a second), the classic
  way 8-bit music plays chords.
- **Drums:** the Game Boy's sound channels as its games made drums of them: a kick on the wave channel (a 4-bit sine
  that drops, with a noise click), snare and hats on the noise channel (its shift register, low clocks, a 4-bit volume
  that steps down every n/64 s, the length counter; one channel, so a hat cuts the snare), perc on a pulse channel; each
  channel's level eased over half a millisecond, so nothing clicks. Five gritty kits (GRITTY, RUMBLE, CRUNCH, DUSTY,
  BLAST) and 20 grooves: platformer, overworld, shuffle, castle, boss fight, racing, dungeon, shooter, puzzle, title,
  bounce, underwater, space, chip house, turbo, chip breaks, chip funk, chip hip hop, gallop, credits.
- **DRUM STUDIO:** build a groove of your own: 16 steps on 4 tracks (kick, snare, hats, perc), a kit, a swing, and keep it
  in one of 20 user slots (kept in the flash, in the backup too).
- **FX:** a bitcrusher (fewer bits, a lower sample rate), delay, chorus, reverb, and the sidechain (GROOVE).
- **Loop:** press REC, play up to 8 bars of chords (REC again closes it at its bar), and they play round while you play the
  melody on top, or build drums in the studio.
- **The game:** an early-80s vertical shooter of its own on the screen: a dotted grid rushing towards you, a formation of
  pixel invaders swaying at the top, some diving at the ship in arcs and firing, a saucer now and then. The ship flies by
  itself (it dodges, and lines up under the invaders) and fires on every key you play: a chord a double shot, a melody
  note one. One screen for every page.
  - **Combo:** keys played on the beat (an eighth, 70 ms either side) count up a combo: x2 from 4, x4 from 12, x8 from 24
    in a row; one off the beat ends it.
  - **Sound effects made of the music:** hits, blasts, the saucer, a wave cleared, a boss: 8-bit effects whose notes are
    the chord that plays, each on the next sixteenth: the game plays along in key and in time.
  - **HURRY UP:** each wave cleared, the tempo a little faster (up to +24 BPM); every fourth wave a boss (a mothership
    firing volleys), and the music goes up a key. A new set: its own tempo and key again.
  - **8-BIT:** as the old sound chips, no full chords: each one a fast arpeggio.
  - **ATTRACT:** nobody playing for 40 s, the game plays itself as an arcade does, INSERT COIN blinking; any key stops it.
  - **Unlocks:** the points ever scored unlock the palettes (six of the era: radar, vector, neon, amber, ice, ultra) and
    the drum kits in the studio. The high score is kept.

## Controls

| Control | What it does |
| --- | --- |
| Black keys | The set's chords. With a rhythm the chord keeps playing (the same key again stops it); without one (HELD) it plays while you hold the key. The black keys right of the chords play the melody too |
| White keys | The melody |
| SELECT | Set (its own sounds, tempo, arpeggio and drums come with it) |
| ALGORITHM | Chord rhythm: HELD, FULL (held, with the drums), quarters, eighths, and the 8-bit games' own: upbeat (oom-pah), buzz (clipped sixteenths), march, shuffle, punch (3 + 3 + 2 stabs), dotted, rush. A set brings its own |
| PRESET | The chords' sound |
| K1..K4 | The page's four settings (shown at the bottom of the screen) |
| FX | Delay, crush, chorus, reverb |
| SEL | Chords: key, voicing, bass note, level. SEL again: GAME: SFX (the sound effects' level), HURRY UP, 8-BIT, ATTRACT |
| ARP | The arpeggiator: mode, rate (1/4 .. 1/32, triplets, FAST, CHIP), flow, swing |
| ENV | Groove: BPM, swing, density, sidechain |
| LFO | Bass: sound, level, riff, filter |
| EDIT | Melody: FOLLOW (smart / root), level, space, preset. EDIT again: MELODY 2: glide, octave, vibrato, ASSIST |
| GLO | Drums: style (the 20 grooves, then USER 1 .. USER 20), kick, hats, snare |
| HOME | Back to the main page. Held: the title and your progress |
| REC | The loop: ready → the first chord records up to 8 bars (REC closes it) → it plays round. Held 1 s: cleared |
| PLAY | Stops the loop and starts it again from its start |
| SEQ | **The DRUM STUDIO** (SEQ again: back) |
| SAVE | The music heard from outside the room |
| OCT- / OCT+ | Octave |
| HOME + REC held 3 s | Back to the first-start settings (your progress and your grooves stay) |

### DRUM STUDIO (SEQ)

| Control | What it does |
| --- | --- |
| The 16 white keys | The 16 steps of the track (they light up; the black keys stay dark): a tap sets an accent, again a soft hit, again off. On the hats also an open hat and a roll |
| K1 | The track: KICK, SNARE, HATS, PERC |
| K2 | The kit |
| K3 | The groove's own swing |
| K4 | The user slot SAVE keeps it in (a `*`: a groove is there already, SAVE replaces it) |
| PLAY | The drums alone, to listen while you build (the loop still plays, if one runs) |
| REC | Clears the track |
| SAVE | Keeps the groove in the slot; STYLE is then that slot |

The studio starts from the groove that plays (a built-in one or a user slot): change one, then SAVE it as your own.

Settings save themselves a few seconds after the last change; the progress after a few quiet seconds.

Chords and bass go out as MIDI over USB (channel 1), and an incoming MIDI clock sets the tempo.

## Building

Push to GitHub: the workflow builds the firmware (`.fwsc`) on every push (Actions → Artifacts). A tag `v0.1`, `v0.2`...
(or a release made on GitHub with such a tag) builds a release with the `.fwsc` attached.

Locally (Linux x86-64), the simulator and its tests (the screens' pixel type is fm1-base's Terminus set):

    git clone --recursive https://github.com/swtdr34mz-afk/INSERT_COIN && cd INSERT_COIN
    X0X_FONTSET=terminus python3 fm1-base/tools/build.py . --host
    build/host/insertcoin_host tests/basic.txt build/host     # sets, sounds, crush, the drum studio, the loop
    build/host/insertcoin_host tests/run.txt build/host       # the run, a mission, the progress kept
    build/host/insertcoin_host tests/melody.txt build/host    # the melody follows the chords

## Licence and credits

GPL-3.0-only (see `LICENSE`), as Blop / OSR-1 it is based on. fm1-base and felucca-bsp stay under MPL-2.0. The intro's
title type is Press Start 2P (SIL OFL 1.1). The installable package carries three files of JieLi's AC79 SDK (Apache-2.0).
Every borrowed part is listed in `CREDITS.md`.

## MIDI CC

Every knob from MIDI CC (any channel), the same scheme in every swtdr34mz FM-1 firmware: each page's K1-K4, the
pages in their order, from CC 20 up; 0..127 spread over the knob's range.

| page | K1 | K2 | K3 | K4 |
|---|---|---|---|---|
| MAIN | 20 | 21 | 22 | 23 |
| FX | 24 | 25 | 26 | 27 |
| CHORDS | 28 | 29 | 30 | 31 |
| GROOVE | 32 | 33 | 34 | 35 |
| BASS | 36 | 37 | 38 | 39 |
| MELODY | 40 | 41 | 42 | 43 |
| DRUMS | 44 | 45 | 46 | 47 |
| MELODY 2 | 48 | 49 | 50 | 51 |
| GAME | 52 | 53 | 54 | 55 |
| ARP | 56 | 57 | 58 | 59 |
| DRUM STUDIO | 60 | 61 | 62 | 63 |

**PROGRAM CHANGE** 0..n picks the set (1 = the second, and so on).

## v0.10.0: MIDI CC

<!-- no-announce -->
Every knob from MIDI CC: each page's K1-K4 in the pages' order from CC 20 (MAIN 20-23 ... DRUM STUDIO 60-63),
0..127 over the knob's range - the scheme all swtdr34mz FM-1 firmwares share. PROGRAM CHANGE picks the set.
(Thanks eighthblackbird for the wish!)

