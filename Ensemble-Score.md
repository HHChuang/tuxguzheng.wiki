# Ensemble Score (Multiple Instruments)

An **ensemble score** (合奏譜) is a piece for several instruments: a guzheng with a violin, a flute, a voice,
another guzheng... Each instrument is a track. TuxGuzheng shows and prints them together, line by line, as a
**full score**, or prints one instrument's **part** on its own (e.g. only the guzheng).

![もののけ姫, violin and guzheng, jianpu full score](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/mononoke-hime-jianpu.png)

Example: [mononoke-hime.tg](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/mononoke-hime.tg),
Joe Hisaishi's *もののけ姫* for violin and guzheng. The violin and guzheng parts were transcribed by G.H.-H. Chuang[^mononoke].
It has three tracks:

| Track | Notation | Sound |
| --- | --- | --- |
| Violin | standard (staff) | Violin |
| Guzheng | Guzheng (Jianpu), tuned C D E♭ G A♭ | Koto |
| Guzheng - left hand | Guzheng Left Hand | Koto |

[^mononoke]: Transcribed from the ensemble score 《幽靈公主合奏版總譜 (二胡、古箏、小提琴、鋼琴)》 on [蟲蟲鋼琴譜 gangqinpu.com](http://www.gangqinpu.com/html/19472.htm). LilyPond score: [HHChuang/MusicalScorePractice](https://github.com/HHChuang/MusicalScorePractice).

## Add an instrument

1. *Track → Add Track*. A new track is a guzheng in D; change it in *Track → Properties*:
   - **Name:** the instrument name written left of the lines (e.g. `Violin`, `Flute`, `Guzheng 2`);
   - **Notation:** *Guzheng (Jianpu)* for a guzheng, the standard notation for other instruments;
   - **Instrument:** the sound (e.g. *Violin*), and the strings in the tuning settings (a violin: G3 D4 A4 E5).
2. For the guzheng left hand, select the guzheng track and choose *Track → Add Guzheng Left Hand Track*
   (see [Left Hand](Left-Hand)).
3. Enter the notes of each track as usual. Click a track in the track list to edit it.

## Instrument names

The name of each instrument is written left of its lines:

| Track | First line | Next lines |
| --- | --- | --- |
| guzheng, default name ("Track 1") | `Guzheng` | `Zheng` |
| guzheng, your own name | your name | `Zheng` |
| other instrument | its track name (or its sound when the name is "Track 2") | the start of the name (`Recorder` → `Reco.`) |

A guzheng right-hand track and its left-hand track share one name, centred on both rows.

- **Print / PDF:** on by default, option **Print instrument names left of the lines** (command line:
  `--no-instrument-name` to leave them out).
- **On screen:** *View → Layout → Show Instrument Names (Page Layout)*, off by default.

## Full score or one part

### On screen

- *View → Layout → Multitrack* shows all the instruments, line by line. Turn it off to see only the selected
  instrument (a guzheng right hand is still shown with its left hand).

### Print and PDF

*File → Print* or *File → Export → Export PDF*, then choose in the dialog:

| You want | In the print dialog | Command line |
| --- | --- | --- |
| **Full score** (all the instruments) | track: **All** | (default) |
| **Guzheng part** (both hands) | track: the **Guzheng** track (or its left-hand track) | `--track 2` (the track number, 1 = first) |
| **Violin part** | track: the **Violin** track | `--track 1` |

```sh
misc/guzheng-pdf-export.sh docs/guzheng/mononoke-hime.tg score.pdf   --display jianpu             # full score
misc/guzheng-pdf-export.sh docs/guzheng/mononoke-hime.tg guzheng.pdf --display jianpu --track 2   # guzheng only
misc/guzheng-pdf-export.sh docs/guzheng/mononoke-hime.tg violin.pdf  --display staff  --track 1   # violin only
```

Example PDFs: full score [jianpu](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/mononoke-hime-jianpu.pdf),
[staff](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/mononoke-hime-staff.pdf),
[staff + jianpu](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/mononoke-hime-both.pdf);
**guzheng part only** [jianpu](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/mononoke-hime-guzheng.pdf).

| Full score | Guzheng part only |
| --- | --- |
| ![full score](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/mononoke-hime-jianpu.png) | ![guzheng part](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/mononoke-hime-guzheng.png) |

The full score (a song with a guzheng track, all tracks printed):

- every line has the same measures for all the instruments, top to bottom in the order of the tracks;
- a guzheng right hand and its left hand are joined by a brace; a system line joins all the instruments;
- the staves are close together, as on printed scores: two staves one above the other share the room between
  them (at least 4 line spacings between instruments, 3.5 inside a guzheng grand staff), with only half a
  line spacing kept under each staff;
- the tempo is written once, above the first instrument;
- the string setting (定弦) at the top is that of the first guzheng track.

When you print one track, or a song without a guzheng track, the instruments are printed one after the
other, each from a new page, as in TuxGuitar.

## Which notation each instrument gets

| Notation display | Guzheng | Violin, flute, voice, ... (no frets) | Guitar, bass |
| --- | --- | --- | --- |
| Staff only | staff (grand staff with the left hand) | staff | staff |
| Jianpu only | jianpu | **staff** | tablature |
| Staff + jianpu | staves, then jianpu rows | **staff only** (no tablature) | staff + tablature |

Instruments without frets have no tablature: in a song with a guzheng they are always written on a staff
only, on screen and in print, whatever the notation display.

All the staves are written at the pitch you hear (concert pitch), except guitars and basses, which keep
TuxGuitar's guitar convention (written one octave above the sound).

## Limits

- Lyrics belong to one track: add them to the melody track (*Track → Lyrics*). The lyric row is only on
  tracks that have lyrics.
