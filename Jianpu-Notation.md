# Jianpu Notation

Guzheng tracks (*Track → Properties → Notation: Guzheng (Jianpu)*) show jianpu in place of the
tablature.

![Mo Li Hua, jianpu](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/molihua-two-tracks-jianpu.png)

## What is drawn

| Music | Jianpu |
| --- | --- |
| Pitch | `1`–`7`, relative to the key (`1=D`) |
| Octave | dots above (higher) or below (lower) the digit |
| Sharp / flat | `#` / `b` before the digit (`#4`, `b7`) |
| Eighth, sixteenth, ... | 1, 2, ... lines under the digits, joined within a beat |
| Half / whole note | dashes: `5 –`, `5 – – –` |
| Dotted quarter / eighth | dot after the digit: `3·`; in a chord, after each digit |
| Rest | `0` (half rest `0 0`) |
| Chord | digits stacked, highest pitch on top |
| Tie | arc above the digits |
| Tremolo (搖指) | three slashes right of the digit, dashes after them: `6⫻ – –` |
| Arpeggio (琶音) | wavy line left of the chord (*Beat → Upstroke / Downstroke (brush)*) |
| Left hand | a left-hand track: second row under the right hand, joined by a brace (see [Left Hand](Left-Hand)) |
| Notes outside the tuning | in red (see [Tunings and String Setting](Tunings-and-String-Setting)) |
| Key, tempo | `1=D ♩=72` on one line at the beginning; `1=` again only when the key changes |
| Time signature | at the start, on each hand's row |
| Tuning change (定弦) | above the measure: the strings to move, e.g. `Tuning 3→4 (1=G)` (with the interface in 繁體中文: `定弦 3→4 (1=G)`) |
| Vibrato | wavy line above (TuxGuitar effect mark) |
| Accent (重音), harmonic (泛音) | `>` and `○` above the digit, next to the fingering symbol |

## Layout

As on printed guzheng sheets, on screen and in print:

- each line is only as high as its own notes need: one digit row unless the line has chords, room for octave
  dots and duration lines only where the line has them, a fingering-mark row only on lines with marks;
- stacked chord digits are close together (room for one octave dot);
- about 3 to 6 measures per line, as on printed sheets: 3 when a line has eighths and sixteenths, at most 6
  short measures;
- the notes of all the tracks of a measure (right and left hand, a full score) are placed on one shared
  timeline, so they line up beat by beat; each moment gets the room of its shortest note, not an even grid set
  by the shortest note of the measure. Short notes are close together, with room for the digit and for a `#`
  or `b` before a note, and half and whole notes keep room for their dashes (`5 –`, `5 – – –`);
- the time signature is written on each jianpu row, also in the editor when the staff is shown above;
- a row for lyrics only when the track has lyrics.

## How the numbers are computed

- **Which note is `1`:** the tonic of the key signature: 2 sharps = D major = `1=D`. If the key signature
  has no sharps or flats, the key comes from the guzheng tuning. A `1 2 3 5 6` tuning gives its own key,
  and another scale gives the only major key that contains all its notes (see
  [Tunings and String Setting](Tunings-and-String-Setting)).
- **Movable do or fixed do:** *View → Layout → Jianpu Numbering (Guzheng)* chooses which note is `1`:
  - *Movable Do (首調)* (default): `1` is the key of the piece, as above.
  - *Fixed Do (固定調)*: `1` is always C (`1=C`), so in D major D is `2`, F♯ is `#4` and A is `6`.
  - *Key of the Guzheng Tuning (定弦)*: `1` is the key of the tuning used in the measure, even when the key
    signature says otherwise; tunings that are not `1 2 3 5 6` fall back to the key of the piece.

  Only the jianpu changes (digits, octave dots, `1=` label, string setting), not the staff or the sound.
  The print and PDF options have the same choice.
- **Which octave has no dots:** the octave that starts at the tonic between middle C (C4) and B4. In
  `1=D`:

  | Note | D2 (lowest string) | D3 | D4 | D5 | D6 (highest string) |
  | --- | --- | --- | --- | --- | --- |
  | Jianpu | `1` + 2 dots below | `1` + 1 dot below | `1` | `1` + 1 dot above | `1` + 2 dots above |

- **Staff and jianpu agree:** the staff of a guzheng track is written at the pitch you hear (concert
  pitch), so the `1` of `1=D` is the D4 just below the treble staff. Other instruments (violin, flute,
  ...) are also at concert pitch; guitars and basses keep TuxGuitar's guitar convention (written one octave
  higher). MusicXML export follows the same rule.

## Selecting and editing

- Click a digit to select its note. The caret highlights the digit, or the lowest row when nothing is
  selected.
- Notes are entered with the guzheng view, the staff or the keyboard: see [Entering Notes](Entering-Notes).
  Typing jianpu digits directly is planned (see [Roadmap](Roadmap)).

## Not drawn in jianpu yet

Grace notes, slurs over several notes and dynamics. Some of these are shown on the staff. See [Roadmap](Roadmap).
