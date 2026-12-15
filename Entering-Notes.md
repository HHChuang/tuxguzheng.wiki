# Entering Notes

There are several ways to put notes into a guzheng track. They can be mixed: use whichever is quickest for
the passage.

| Way | How | Best for |
| --- | --- | --- |
| [Guzheng view](#1-guzheng-view-click-a-string) | click a string of the small guzheng at the bottom of the window | open strings, chords, thinking in strings |
| [Mouse on the staff](#2-mouse-on-the-staff-score-edition-mode) | click a line or space of the staff | copying from a staff score; notes outside the tuning |
| [Keyboard](#3-keyboard) | arrow keys to the string, then a number | fast entry, pressed notes |
| [Piano view](#4-piano-view) | click a piano key | thinking in pitches |
| [Import](#5-import-a-file) | open a MIDI or Guitar Pro file | music that already exists as a file |

How to make a **pressed note (按音)** is explained [below](#pressed-notes-按音).

**Left-click** = the normal click (left mouse button, one finger on a trackpad). **Right-click** = right mouse
button, or a two-finger click on a trackpad. Each step says which one.

In every case the note goes to the **caret**: the current beat (shown with a frame), in the track and voice
of the caret. Move it with **`Tab`** or **`→`** (next note), **`Shift Tab`** or **`←`** (previous note), the
**scroll wheel** over the guzheng view, or click a note or digit in the score. A new note gets the **current duration**: **`⌥1`–`⌥7`** (Option + number: whole, half, quarter,
eighth, 16th, 32nd, 64th) or the *Duration* section of the left sidebar. The same keys change the duration of
the selected note.

## Fast workflow: one hand on the mouse, one on the keyboard

The quickest way to enter a guzheng part, without moving the hands:

| Hand | Does | How |
| --- | --- | --- |
| right, on the mouse | open note / pressed note | **left-click** / **right-click** a string in the guzheng view |
| right, on the mouse | next / previous note | **scroll wheel** down / up over the guzheng view (two-finger swipe on a trackpad) |
| left, on the keyboard | next / previous note | **`Tab`** / **`Shift Tab`** |
| left, on the keyboard | duration | **`⌥1`**–**`⌥6`**: whole, half, quarter, eighth, 16th, 32nd |
| left, on the keyboard | rest | **`r`** |
| left, on the keyboard | undo | **`⌘Z`** |

For example, `⌥4` (eighths), left-click a string, `Tab`, left-click, `Tab`, right-click (pressed), `Tab`, `r`
(rest) ... Moving past the last beat of the piece adds a new measure.

## 1. Guzheng view: click a string

![The guzheng view: 21 strings with their bridges, the green strings, and the notes of the current beat](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/guzheng-view.png)

1. Turn it on with *View → Layout → Show Guzheng* (guzheng icon). It stays on the next time you start.
2. Put the caret on the beat where the note goes.
3. **Left-click a string**: its open note is added to the beat (blue). Left-click more strings for a chord.
   Left-click it again to remove the note.
4. **Right-click a string**: the note is **pressed** (按音), one semitone higher (`+1`, red). Right-click it
   again for `+2`, once more to go back to the open string.
5. Move on with the buttons above the strings:

   | Button | Does |
   | --- | --- |
   | `‹` `›` | previous / next beat (also: scroll wheel over the strings, `Tab` / `Shift Tab`) |
   | note buttons (whole … 32nd) | the duration: click one to set it, the current one is pressed in. Keys: `⌥1` … `⌥6` |

What you see:

- string 1 (the highest) at the bottom, nearest to you, as when you sit at the instrument; each string with its
  jianpu digit, note name and number on the right;
- the green strings in green;
- the legend at the top left: **blue** = right hand, **purple** = left hand, **red** = pressed note, with
  `+1`, `+2` (semitones) left of the bridge. Purple dots appear only in a piece with a left-hand track;
- the string setting of the measure above the strings. After a tuning change (定弦) the strings follow the new
  tuning.

Each click also puts the caret on that string, so the keyboard acts on the note you just clicked, e.g.
`Shift →` to press it one more semitone.

For the left hand, first left-click a note of the left-hand track in the score (or move the caret into it):
clicks on the strings then add notes to that track (purple).

## 2. Mouse on the staff (Score Edition Mode)

![Score Edition Mode: the pencil selected in the Edit section](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/enter-score-edition.png)

*Score Edition Mode: the pencil is selected in the* Edit *section (top left). Click the staff to add a note.*

The staff must be shown: *View → Layout → Notation Display → Staff Only* or *Staff + Jianpu (Compare)*.

1. Choose **Score Edition Mode**: the pencil in the *Edit* section of the left sidebar (or the *Edit* menu).
   The arrow next to it is *Selection Mode*, to select without adding notes.
2. **Left-click a line or space** of the staff at the beat: that pitch is added. Left-click the note again to
   remove it.
3. TuxGuzheng puts the note on the string that has this pitch open. If no open string has it, the note goes
   on the string just below and is **pressed**, e.g. in `1=D` a G (`4`) goes on the F# string (`3`) pressed by
   one semitone, and is shown in red.

Sharps and flats follow the key signature: in `1=D` the F line gives F#. **Sharp/Flat Mode** (the button
after the pencil) turns this around: a note of the key signature becomes natural, any other note gets a sharp
(a flat in flat keys).

## 3. Keyboard

![The caret: a frame around the first digit](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/enter-keyboard-caret.png)

*The caret is the frame around the first `3`: the number keys set the note on its string.*

The caret is on a beat **and on a string**. Number keys set the note on that string. Keys are for macOS;
on Windows and Linux, `Ctrl` replaces `⌘` where shown.

| Key | Does |
| --- | --- |
| `↑` `↓` | caret to the next higher / lower string |
| `Tab` `Shift Tab` | next / previous note (beat), under the left hand |
| `←` `→` | previous / next note (beat): no need to click the jianpu |
| `⌘ ←` `⌘ →` | previous / next measure (Windows/Linux: `Ctrl ←` `Ctrl →`) |
| `0` | open string (no press) |
| `1`, `2`, ... | the string pressed up by 1, 2, ... semitones (按音) |
| `⌥1` … `⌥7` (Option + number; Windows/Linux: `Alt`) | duration: `⌥1` whole, `⌥2` half, `⌥3` quarter, `⌥4` eighth, `⌥5` 16th, `⌥6` 32nd, `⌥7` 64th |
| `+` `-` | one step longer / shorter duration |
| `*` | dotted note on / off |
| `/` | triplet (and other divisions) |
| `l` | tie to the previous note |
| `r` | insert a rest (also `Enter` on a numeric keypad; Windows/Linux: `Ins`) |
| `⌫` (delete) | delete the note (or the rest) (Windows/Linux: `Del`) |
| `Shift ←` `Shift →` | the selected note a semitone lower / higher, on the same string |
| `Shift ↑` `Shift ↓` | the selected note to another string, same pitch |
| `⌘1` `⌘2` | voice 1 / voice 2 (Windows/Linux: `Ctrl 1` `Ctrl 2`) |

The keys can be changed in *Tools → Shortcuts*, which also shows the ones for your system.

Typing jianpu digits directly (`1`–`7` = do–ti) is planned: see [issue #3](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md).
Today the number keys mean **semitones on the string**, as on a guitar.

## 4. Piano view

![The Piano Editor with the notes of the current beat in blue](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/enter-piano.png)

*The Piano Editor, with the notes of the current beat (D4 and G4) in blue.*

*View → Show Piano* opens the Piano Editor window. Left-click a key to add that pitch at the caret, left-click it again to remove it.
The note goes on the lowest free string that can play it, open or pressed.

## 5. Import a file

*File → Open* reads Guitar Pro and TuxGuitar files; MIDI is under *File → Import → MIDI…* (in *File → Open*
MIDI files are greyed out). After importing, set the track to *Track → Properties → Notation: Guzheng (Jianpu)*
and choose a guzheng tuning: the notes keep their pitch and are shown in jianpu. Opening MusicXML directly and
reading jianpu scans are planned ([#5](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md), [#4](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md)).

### From a printed staff score (photo, scan or PDF)

A photo or scan of a staff score can be read by Audiveris and turned into a guzheng `.tg` with one command
(`misc/omr2tg.sh score.png`): see [Score Recognition (OCR)](Score-Recognition).

## Pressed notes (按音)

![A pressed note in the guzheng view: red, with +1 left of the bridge](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/enter-pressed-note.png)

*A pressed note in the guzheng view: `4` (G) on the `3` string, pressed up one semitone, is red with `+1` and an
arrow left of the bridge. The blue dot above it is `1`, on its open string.*

A pressed note is a pitch that no open string has, played by pressing a string left of its bridge. In
TuxGuzheng it is a note on a string with a **number above 0**: the semitones the string is pressed up. It
plays at the pressed pitch, is written in jianpu as the pitch you hear, and is red in the guzheng view
(`+1`, `+2`).

Example in `1=D`: `4` (G) has no open string. It is played on the `3` string (F#) pressed up by one semitone.

Three ways to make one:

1. **Guzheng view**: **right-click** the string. Once = `+1`, twice = `+2`, a third time = open again. Step by
   step: see the pictures below.
2. **Keyboard**: move the caret to the string with `↑` `↓`, then type the number of semitones: **`1`** for
   one semitone, **`2`** for two. Or select a note and press `Shift →` once per semitone.
3. **Staff**: in Score Edition Mode left-click the pitch you want (G). TuxGuzheng puts it on the string below,
   pressed.

To make it an open string again: right-click it until it is open, or select it and type `0`.

### Step by step: a pressed `4` in the guzheng view

Example in `1=D`: `4` (G) is played on the `3` string (F#4, string 9), pressed up one semitone.

**Step 1.** Put the caret on the beat (here an empty beat, `0` in the jianpu). Then **right-click the `3`
string** ① (two-finger click on a trackpad).

![Step 1: right-click the 3 string](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/enter-step1-click.png)

**Step 2.** The note is pressed ②: a red dot on the string, `+1` and an arrow left of the bridge, and a red
`4` in the jianpu. It plays as G.

![Step 2: the pressed note, red with +1, and a red 4 in the jianpu](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/enter-step2-result.png)

**More:** right-click the string again for `+2` (`#4`), once more to go back to the open `3`. Left-click it to
remove the note.

### Pressed note or slide (滑音)?

The pressed notes above are **held**: the string is pressed before plucking and the pitch does not move.
When the pitch moves while the note sounds (上滑音, 回滑音, 下滑音), use the `⤴` button *Press note, slide
(bend)…* in the *Effects* section, which writes `2↗3`, `5∧6` and plays the slide. It also has a *Press note*
(按音) choice, written as a bend; both kinds of pressed note sound the same. See
[Guzheng Notation and Techniques](Guzheng-Notation#the-按音--滑音-dialog).

## After entering

- **Techniques** (托 抹 勾 …, 搖指, 琶音 …): select the notes, then the buttons in the *Effects* section. See
  [Guzheng Notation and Techniques](Guzheng-Notation).
- **Notes outside the tuning** are red in the score: they need pressing. To change the tuning instead, see
  [Tunings and String Setting](Tunings-and-String-Setting).
- *Edit → Undo* undoes any step.
