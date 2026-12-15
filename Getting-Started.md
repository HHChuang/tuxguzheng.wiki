# Getting Started

This page takes you through writing a short guzheng piece in 1=D, from start to finish. To see a finished
example, open
[docs/guzheng/molihua-two-tracks.tg](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/molihua-two-tracks.tg)
(*Mo Li Hua*, with a left-hand track).

## 1. Make a guzheng track

*File → New* already gives you one. TuxGuzheng's defaults are:

| Setting | Default |
| --- | --- |
| Notation | **Guzheng (Jianpu)** |
| Tuning | 21 strings, **D (1=D)**: `1 2 3 5 6` from D2 to D6 |
| Key signature | **D major** (2 sharps) → `1=D` |
| Sound | **Koto** (General MIDI has no guzheng; Koto is the closest) |
| Effects menu | **Guzheng Techniques** (switch back with *Beat → Effects → Guzheng Techniques*) |

*Track → Add Track* adds the same kind of track.

To change them for a piece:

1. *Track → Properties*: **Notation** (guzheng, guzheng left hand, or tablature for another instrument),
   the tuning (preset **Guzheng → 21-String → G (1=G)**, ..., or your own scale), the instrument.
2. *Composition → Key Signature*, matching the tuning.

## 2. Set the key and time signature

- *Composition → Key Signature*: **2 sharps** for `1=D` (1 sharp for `1=G`, none for `1=C`, ...). With no
  sharps or flats, the jianpu takes `1=` from the tuning instead.
- *Composition → Time Signature*, e.g. 2/4.

## 3. Enter the right hand

There are several ways to enter notes (the guzheng view, the mouse on the staff, the keyboard); see
[Entering Notes](Entering-Notes). With the keyboard:

Notes are entered as on a guitar: choose a **string** and a **fret**. On a guzheng the fret is the
number of semitones the string is pressed up (按音); it is usually 0. The jianpu updates as you type:

- In the D tuning, string 11 is D4 = `1`, string 10 is E4 = `2`, string 9 is F#4 = `3`, and so on.
  String 1 is the highest (D6) and string 21 the lowest (D2).
- `→` goes to the next note, `←` to the previous one. Click a digit to select its note.
- Duration: `⌥1` whole, `⌥2` half, `⌥3` quarter, `⌥4` eighth, `⌥5` 16th (Option + number), or the *Duration*
  section of the left sidebar.

## 4. Enter the left hand

*Track → Add Guzheng Left Hand Track*, then enter the left-hand notes the same way in the new track. Both
hands are shown together, joined by a brace. See [Left Hand](Left-Hand).

## 5. Look at it three ways

*View → Layout → Notation Display*:

| Choice | Shows |
| --- | --- |
| Staff Only | the staff (五線譜), at the pitch you hear |
| Jianpu / Tablature Only | the jianpu (guzheng tracks); other tracks show tablature |
| Staff + Jianpu / Tablature (Compare) | both, aligned beat by beat |

You can give each choice a keyboard shortcut in *Tools → Shortcuts*.

## Guzheng view

![The guzheng view: 21 strings with their bridges, the green strings, and the notes of the current beat](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/guzheng-view.png)

*The guzheng view with 茉莉花 in `1=D`: the right hand (blue) on string 9 (F#4), the left hand (purple) on strings
13 and 16 (A3, D3), the green strings in green. Above it: buttons to move the caret and change the duration, and
the string setting of the measure.*

*View → Layout → Show Guzheng* (guzheng icon) shows a guzheng seen from above at the bottom of the window,
like *Show Fretboard* for a guitar:

- one line per string, the highest (shortest) string 1 at the bottom, nearest to you, with its jianpu digit,
  note and number;
- the bridges (雁柱) on a diagonal; the right hand plucks on the right of them;
- the **green strings** in green: strings 3, 8, 13, 18 on a 21-string guzheng (the `5` strings in D).
  They stay the same strings after a tuning change;
- the notes of the current beat (or the one playing): blue on their string, red when pressed (按音, with
  `+n` semitones left of the bridge), purple for the left-hand track;
- the tuning (定弦) of the current measure in the toolbar.

**Left-click a string** to add or remove its open note; **right-click** it to press it (按音: `+1`, `+2`, then
open again). Step by step: [Entering Notes](Entering-Notes#1-guzheng-view-click-a-string).

## 6. Play, print, export

- Play back with the transport controls, as in TuxGuitar. Both hands play.
- *File → Print* (options, preview, Print, Export PDF) or *File → Export → Export PDF*: see [Printing and PDF](Printing-and-PDF).
