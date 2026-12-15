# Tunings and String Setting (定弦)

The tuning of a guzheng is called its string setting (定弦). This page covers the standard tunings, your own
scales, changing the tuning in a piece, how the string setting and the notes outside the tuning are shown, and
the tuning suggestions.

Defaults start in **D (1=D)**, the most common guzheng tuning.

## How a guzheng is tuned

A guzheng has one string per note. Each string is tuned by sliding its bridge (雁柱), so it gives one pitch when
it is plucked open. The usual tuning is pentatonic: the strings play `1 2 3 5 6` (do re mi sol la) in every
octave, and there is no open string for `4` and `7`. In D (`1=D`) the strings are D E F♯ A B, repeated over
four octaves. Moving the bridges changes the key, or the scale itself.

A note with no open string has to be made by pressing (按音): the left hand pushes the string down on the
left of the bridge and raises its pitch, e.g. `3` pressed up to `4`, or `6` up to `7`. Pressed notes are harder:
the pitch depends on how hard the string is pushed, the left hand cannot play its own notes at the same time,
and fast passages with many pressed notes are hard to keep in tune. Before playing a piece, players therefore
choose a tuning that puts as many of its notes as possible on open strings. Sometimes they choose another key,
and sometimes they move just a few bridges, e.g. a low `6` string up to `7` for a bass line.

TuxGuzheng helps with each step: presets for the 12 keys, any other scale in one step, tuning changes inside a
piece, the notes that need pressing shown in red, and suggestions for the tuning with the fewest of them.

## The 12 standard tunings

*Track → Properties*, open the tuning settings, preset **Guzheng → 21-String**. Each preset is the
pentatonic scale `1 2 3 5 6` of its key, from about D2 to D6. They are listed most-used first:

| Tuning | Key signature | Lowest string | Tuning | Key signature | Lowest string |
| --- | --- | --- | --- | --- | --- |
| D (1=D) | 2 sharps | D2 | E (1=E) | 4 sharps | C#2 |
| G (1=G) | 1 sharp | D2 | bE (1=bE) | 3 flats | Eb2 |
| C (1=C) | none | D2 | B (1=B) | 5 sharps | C#2 |
| F (1=F) | 1 flat | D2 | bA (1=bA) | 4 flats | Eb2 |
| A (1=A) | 3 sharps | C#2 | #F (1=#F) | 6 sharps | C#2 |
| bB (1=bB) | 2 flats | D2 | bD (1=bD) | 5 flats | C#2 |

Starting from D, each step around the circle of fifths moves the bridges of **one** note by a semitone:

- D → G: every F# string goes up to G
- D → A: every D string goes down to C#

This is how players retune, and it is how the presets were computed.

## Your own scale

Many pieces use another scale, for example `5 7 1 2 4` in place of `1 2 3 5 6`. In the tuning dialog,
the **Guzheng scale** panel sets all the strings at once:

1. **Key (1=):** choose the key, e.g. `G`.
2. **Notes in one octave:** type jianpu digits separated by spaces, e.g. `5 7 1 2 4`. Put `#` or `b` before
   a digit for a sharp or flat (`1 2 4 5 b7`). The order does not matter.
3. Click **Set strings**.

The lowest string is the first note of the scale from C#2 up, then there is one string per note going up.
The number of strings stays the same (21, or your guzheng's count if it has 13 or more). The panel opens
showing the scale of the current tuning, so you can see what a preset is made of.

**To keep it:** click **Save as** next to the presets. It then appears in the custom presets at the top of
the list. You can still change single strings in the string list, e.g. to raise only one string.

Example: 1=G, `5 7 1 2 4` = D F# G A C, 21 strings:

```
5 7 1 2 4 5 7 1 2 4 5 7 1 2 4 5 7 1 2 4 5      (D2 ... D6)
```

### Which `1=` the jianpu uses with your own scale

The key signature decides. If it has no sharps or flats, the key comes from the strings:

- a `1 2 3 5 6` scale gives its own key;
- any other scale gives the **only** major key that contains all its notes (D F# G A C → G major → `1=G`).

Some scales are ambiguous. For example `1 2 4 5 b7` in C (C D F G Bb) is also the `1 2 3 5 6` of Bb, so it
is shown as `1=bB`. In that case, set the key signature.

## Changing the tuning

**For the whole piece:** *Track → Properties*, tuning settings. On a guzheng track the key signature follows the new tuning.
D → G changes 2 sharps to 1 sharp, and the jianpu reads `1=G`. The notes keep their pitch. Measures in
another key (a modulation) are not changed.

**From a measure (in the middle of the piece):** put the caret in the measure, then
*Composition → Tuning Change (Guzheng)...* (定弦). Choose the key and the scale (e.g. `1=G`, `1 2 3 5 6`).

- The bridges move to the nearest note of the new scale. D → G moves the F# strings up to G.
- From that measure up to the next tuning change, the key signature, the jianpu `1=` and the red notes
  follow the new tuning.
- The sheet shows the strings to move above the measure, in jianpu of the old key: `Tuning 3→4 (1=G)` (`定弦 3→4 (1=G)`).
- **Clean** in the same dialog removes the change. *Edit → Undo* also works.
- The notes keep their pitch and playback does not change. String and fret numbers stay counted from the
  track tuning.

## The string setting on the sheet (定弦)

Printed and PDF sheets of guzheng tracks start with the string setting, under the titles. The open strings
are listed from the lowest to the highest, in one of three ways:

| Choice | Shows |
| --- | --- |
| **Staff only** | note heads on a **grand staff** (treble + bass), each with its own sharp or flat |
| **Jianpu only** | two lines: the letter names `D E #F A B D E ...`, and under each its jianpu digit `String setting (1=D): 1 2 3 5 6 1 2 ...` with octave dots |
| **Staff + jianpu** | both, the grand staff first and the jianpu below |

By default (**As the notation**) it follows the sheet: a grand staff when the staff is printed, jianpu on
jianpu-only sheets.

- **Print and PDF:** the choice is next to **Print string setting of guzheng tracks** in the print / PDF
  dialog; untick that box to leave the string setting out. On the command line: `--string-setting
  staff|jianpu|both`, or `--no-string-setting` (see [Printing and PDF](Printing-and-PDF)).
- **On screen:** *View → Layout → String Setting (Guzheng) (Page Layout) → Show String Setting* shows it at the
  top of the page view while you edit (off by default). The same submenu chooses *As the Notation*, *Staff
  Only*, *Jianpu Only* or *Staff + Jianpu*. It is the string setting of the selected guzheng track, or of the
  first one in the multitrack view.

### Colours: green, retuned and unused strings

The colours help to compare the sheet with the real instrument:

| | Staff | Jianpu |
| --- | --- | --- |
| **Green string** (every fifth string: 3, 8, 13 and 18 on a 21-string guzheng) | green note head | green digit |
| **Retuned string** (not on a standard tuning) | red outline around the note head | red line under the digit |
| **Unused string** (no note of the piece is on it) | grey note head | grey letter and digit |

- **Green:** the green strings of the guzheng, so you can find them on the instrument at a glance. In the
  standard D tuning they are the `5` (A) strings. They stay the same strings when the bridges move for
  another key.
- **Red:** a string that is not on a standard tuning, i.e. one you have to retune on its own (a customised
  string setting). The program compares the string setting with the nearest standard tuning (`1 2 3 5 6` in
  the key that needs the fewest bridges moved) and marks every string that differs. A standard tuning has no
  red marks.
- **Grey:** a string that the whole piece never uses, in either hand (also when you print only some measures).
  A pressed note uses the string it is pressed on. Grey comes before green, and stays in black and white.
  The strings swept by 刮奏 and 流水 count only where their notes are written. A piece without notes has no grey.

These red marks are about the **strings**. They are not the red **notes** of the music, which are the notes
outside the tuning (see the next section).

In black-and-white print and PDF, the green strings print black, and the red outlines and underlines print
black, so the retuned strings stay marked.

![String setting of Mo Li Hua (standard D tuning), on a grand staff and in jianpu](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/string-setting-molihua.png)

*A standard tuning: the string setting of
[molihua-two-tracks.tg](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/molihua-two-tracks.tg),
shown as **Staff + jianpu**. In jianpu, the letter name of each string is written above its digit. It is the D tuning, from D2 (string 21) to D6 (string 1): the green strings are
green, nothing is marked red, and the strings the piece does not use are grey.*

![String setting of Mononoke Hime on a grand staff: green strings in green, retuned strings outlined in red](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/string-setting-colours-staff.png)

![The same string setting in jianpu: the letter names above, green digits, retuned strings underlined in red](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/string-setting-colours-jianpu.png)

*A customised tuning: Mononoke Hime is arranged in C D E♭ G A♭ (`1=bE  1 3 4 6 7`). The nearest standard
tuning is `1=bB` (B♭ C D F G). Starting from a guzheng in `1=bB`, eight strings have to be retuned to get the
arranged tuning: the `1` (E♭) and `4` (A♭) strings, marked in red.*

## Notes outside the tuning in red (弦外)

A note that is not on any open string of the tuning has to be pressed (按音, see
[How a guzheng is tuned](#how-a-guzheng-is-tuned)). TuxGuzheng draws these notes
in **red**, in the jianpu (digit and its `#` / `b`) and on the staff (note head and accidental). The check
uses the tuning of each measure, including a tuning change in the piece, and the exact pitch: a note is red
when no open string has that pitch. With the D tuning (D E F# A B), a G or a C# is red, and so is a note above
the highest string. When only one string is retuned (e.g. one low A string up to B), only that low B is open:
a B in another octave is still red unless the tuning has a B string there.

For a pressed note the check uses the pitch you hear. Pressing the 3 string up to 4 gives G in D, so it
is red.

![The Out switch in the left sidebar, and the same measures with the red notes on and off](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/tuning-highlight-switch.png)

*Mononoke Hime, measures 1–4, in the program. With the switch on, the notes that have no open string are red
on the staff and in the jianpu (here the `2` and `5` in `1=bE`, which are F and B♭: the arranged tuning
C D E♭ G A♭ has no F or B♭ string). With it off, they are drawn like the other notes. The notes themselves do not change.*

- Switch: **Out** (弦外) under *Effects* in the left sidebar, or *View → Layout → Highlight Notes Outside the
  Tuning*. Click it to turn the red on or off. On by default. It changes only the display, not the notes or the
  playback.
- Only guzheng tracks are checked.
- A note that is playing uses the playing colour, not red.
- Black-and-white print and PDF turn every colour black. Use the colour option to print the red notes.

## Suggest a tuning (定弦建議)

*Composition → Suggest Tuning (Guzheng)...* (定弦建議) looks at every note of the guzheng track and its
left-hand track and searches for the tuning that leaves the fewest notes outside the tuning (弦外, the red
notes, see [above](#notes-outside-the-tuning-in-red-弦外)). It counts them for every tuning it can reach and
lists the tunings with the fewest.

### How to read the dialog

![Suggest Tuning dialog for もののけ姫: a table of tunings with their red notes and the bridges to move](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/suggest-tuning-dialog.png)

*The dialog for [mononoke-hime.tg](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/mononoke-hime.tg),
drawn with the program's real results for this piece.*

The line above the table gives the total: the piece has 662 guzheng notes, and with the current tuning 185 of
them (28%) are red. The table has one row per suggested tuning:

| Column | Example | Meaning |
| --- | --- | --- |
| **Tuning** | `1=bB  1 2 3 5 6` | the key (`1` is B♭) and the notes of the strings in one octave, in jianpu of that key: here B♭ C D F G, repeated in every octave |
| **Outside the tuning (red)** | `104 (16%)` | 104 of the 662 notes (16%) have no open string with this tuning. **These are notes, not strings.** |
| **Bridges to move** | `1→2 4→5` | the bridges (雁柱) to move from your current tuning, in jianpu of the current key: every `1` string up to `2`, every `4` string up to `5` |

`1 2 3 5 6` are jianpu digits, not note names: they depend on the key. In `1=C` they are C D E G A, in `1=D`
D E F♯ A B, in `1=bB` B♭ C D F G.

The rows come in two groups:

- **Standard tunings:** the 12 standard tunings, one for each key, each with `1 2 3 5 6` in every octave. The
  four with the fewest red notes are listed.
- **Single strings retuned:** a tuning with some strings retuned on their own, each by one or two semitones.
  `Current tuning + 14 strings` is your current tuning with 14 strings retuned; `1=bB  1 2 3 5 6 + 8 strings`
  is the best standard tuning (after moving its bridges `1→2 4→5`) with 8 more strings retuned.
  **At most** sets how many strings you are willing to retune. The default, *as many as help*, uses the
  smallest number of strings that gives the fewest red notes. Choose 1, 2, 3 ... to see the best you can do
  with that many (see the curve below).

**Strings to retune** lists the strings of the selected row: the string number in bold (1 = the highest
string, 21 = the lowest) and its pitch before and after, e.g. **21** C2→D2.

The row with the fewest red notes is selected. When two are equal, the one that changes fewer strings is
selected.

- **Notes of:** the whole piece, or from the current measure to the next tuning change.
- **Apply:** for the whole piece, the tuning of both hand tracks changes; from a measure, a tuning change
  (定弦) is added there. The bridges move as little as possible, the notes keep their pitch, and the key
  signature follows the tuning. *Edit → Undo* undoes it.

### A constrained optimisation

Choosing a tuning is an optimisation problem with constraints, like the problems solved with Lagrange
multipliers[^lagrange] in calculus.

- **What is minimised:** R, the number of red notes. A note is red when no open string has its exact pitch.
- **The variables:** the pitch of each of the 21 strings.
- **The constraints:**
  - each string moves by at most two semitones;
  - the strings keep their order (string 21 the lowest, string 1 the highest);
  - at most k strings are retuned.

Retuning more strings is not always better. A string that moves to a new pitch leaves its old pitch, so every
note on that old pitch becomes red. Moving the B2 string up to C3 helps the C3 notes but makes the B2 notes red.
Sometimes the best answer is a chain: the A2 string, which has no notes, moves up to B2, so that the B2 string
can move up to C3 and no note is lost. Moving one string at a time, always choosing the best single move,
misses such answers. The program therefore searches all the strings together, so its answer is the best of all
(the global minimum), not just a good one.

![Red notes against the number of strings retuned for もののけ姫](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/suggest-tuning-curve.svg)

*Red notes R(k) with at most k strings retuned, for Mononoke Hime. Blue: starting from the arranged tuning.
Green: starting from the standard `1=bB` tuning.*

The curve shows the trade-off. The first strings help most:

- **Blue, the arranged tuning:** 3 strings take the red notes from 185 to 133. After that each string saves
  fewer notes. At 14 strings the curve is flat at 88: no further string helps.
- **Green, `1=bB`:** 104 red notes with no string retuned, and 88 with 8.

This is where the Lagrange multiplier comes in. Give each retuned string a price λ, counted in red notes, and
minimise R(k) + λ·k. Every choice of λ picks one point of the curve: the point where a straight line of slope −λ
touches it from below (the dashed line). In the chart, λ = 5 means "retune a string only if it saves at least 5
red notes", and it picks 4 to 6 strings on the blue curve. A small λ goes further down the curve, towards the
fewest red notes. A large λ stays near the start, with few strings retuned.

In the dialog, *At most* sets k directly. The chart shows what each further string is worth.

The strings and pitches are whole numbers, so calculus does not apply. The program uses dynamic programming
instead. It goes through the strings from the lowest to the highest and, for each possible pitch of each string
and each number of strings retuned, keeps only the best result so far. That is 21 strings × 5 pitches × 5
pitches of the string below × 22 numbers of strings, about 12,000 steps. It takes a fraction of a second and
gives the exact best result for every k at once.

**The example.** With the arranged tuning of Mononoke Hime, C D E♭ G A♭ (`1=bE  1 3 4 6 7`), 185 of the 662
guzheng notes are red. The best standard tuning, `1=bB`, has 104: move the `1` strings (E♭) up to `2` (F) and
the `4` strings (A♭) up to `5` (B♭). From there, retuning 8 more strings brings it down to 88. Retuning 14
strings of the arranged tuning also reaches 88, with a slightly different tuning: two different tunings can
be equally good.

**What it does not count.** Every note counts the same: a long note and a quick grace note, a melody note and an
inner voice. It does not judge how hard a pressed note is to play, and it does not use bends of more than two
semitones. Use it as a starting point and check the red notes on the score.

[^lagrange]: [Lagrange Multiplier Method](https://episte.math.ntu.edu.tw/entries/en_lagrange_mul/index.html), EpisteMath (數學知識), Department of Mathematics, National Taiwan University.

## Where the tunings are stored

- Standard presets: `common/resources/tunings/tunings.xml` (group `Guzheng`).
- Your saved presets: the `tunings.xml` in the TuxGuitar / TuxGuzheng settings folder.
