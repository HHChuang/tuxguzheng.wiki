# Score Recognition (OCR)

Turn a printed **staff score** (a photo, a scan or a PDF) into a TuxGuzheng file with a guzheng track in jianpu.
The notes are read by [Audiveris](https://github.com/Audiveris/audiveris), a free optical music recognition
(OMR) program; the script [misc/omr2tg.sh](https://github.com/HHChuang/tuxguzheng/blob/master/misc/omr2tg.sh) does the rest.

```
photo / scan / PDF ──Audiveris──▶ MusicXML (.mxl) ──▶ MIDI (.mid) ──▶ guzheng track in jianpu (.tg)
                                   + Audiveris book (.omr, to correct)
```

Only staff notation is read: jianpu sheets and handwritten scores are not (reading jianpu is planned,
[#4](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md)).

## Install (once)

1. **Audiveris**: from the [Releases page](https://github.com/Audiveris/audiveris/releases), the macOS file for
   your Mac: `Audiveris-…-macosx-arm64.dmg` (Apple silicon, M1 and later) or `…-macosx-x86_64.dmg` (Intel).
   Open it, accept the licence (GNU AGPL) and drag *Audiveris* to *Applications*. It brings its own Java.
   If macOS says it cannot be opened: *System Settings → Privacy & Security → Open Anyway*.
2. **TuxGuzheng** built from the source ([Installation](Installation)): the script uses its jars.
3. For PDFs: `pdfimages` and ImageMagick (`brew install poppler imagemagick`).

## Take the picture

- A **printed** score, one page per picture, flat, in good light, no shadow over the staves.
- On an iPhone: *Notes → ⋯ → Scan Documents*: the page is straightened and evened out, which recognition
  needs; a plain photo works less well. Send the PDF to the Mac (AirDrop).
- About 300 dpi is best. Pencil marks (fingerings, note names) may be read as symbols: erase them, or delete
  them in Audiveris.

## Convert

**Once:** add this line to `~/.bash_profile`, then open a new Terminal window:

```sh
alias omr2tg='$HOME/Research/tuxguzheng/misc/omr2tg.sh'
```

**Then**, in the folder of the pictures, give the pages of one song in order:

```sh
cd ~/Downloads
omr2tg $name.png IMG_1197.png --title "My Song"
```

It takes about a minute per page and writes `$name.tg` next to the pictures: open it in TuxGuzheng.
Photos (`.heic`, `.jpg`, `.png`) and PDFs both work.

If the result is poor, add an option:

| Option | When |
| --- | --- |
| `--rotate 90` (or `180`, `270`) | the photo was taken sideways |
| `--clean` | shadows or pencil marks on the page |
| `--key 2` | the key is wrong: number of sharps, or flats as negative (`-3` = E♭ major) |

Measures listed as `check measure …` were probably misread: see [Correct the recognition](#correct-the-recognition).
The other files written (`.omr`, `.mxl`, `.mid`) are for correcting and other programs; `--out DIR` writes
them all to another folder.

## What the conversion does

- **Each part becomes a guzheng** (21 strings, jianpu, Koto sound), all in **one** standard tuning (`1 2 3 5 6`)
  with the fewest notes to press, as *Tools → Suggest Tuning (定弦建議)*. The notes keep their pitch. Change the tuning
  afterwards in TuxGuzheng if you prefer another one ([Tunings and String Setting](Tunings-and-String-Setting)).
- **Key signature** from the score (or `--key`), so the jianpu `1=` is the key of the piece.
- **Notes, rests, chords, ties, dots, triplets**, the time signature and the tempo (120 when the score has none).
- **Parts that never play at the same time are joined**: Audiveris can take the voices of the second system
  ("S.", "A." …) for new parts when the first system names them "Sopran", "Alt" …
- **Time signature from the measures** when Audiveris did not recognize it, or misread it (5/8 read as 3/4):
  the length most measures have is used.
- **Every measure keeps the length of its time signature.** A measure that Audiveris read too long or too short
  (`check measure …`) is padded with silence or cut at the bar line, so the mistake stays in that measure and the
  following ones keep their place.

Left out: repeat signs (the music is written once, as on the page), grace notes, chord names, slurs, dynamics,
and key changes after the first one.

## Correct the recognition

Recognition is never perfect. The listed measures (`check measure …`) almost always have a misread note value,
dot or rest; also check accidentals, ties, triplets and the key signature.

1. Open `name.omr` in Audiveris (*File → Open Books…*). The picture and the recognized notes are shown together.
2. Fix the listed measures: select a wrong symbol and delete or replace it, or drag the right one from the
   shape palette. *Book → Save Book*.
3. Convert the corrected book again: `omr2tg name.omr` (no new recognition, a few seconds).
4. Repeat until no measure is listed, then open `name.tg` in TuxGuzheng.

Smaller fixes (a wrong note, a missing tie) are often quicker in TuxGuzheng itself
([Entering Notes](Entering-Notes)).

## Troubleshooting

| Problem | Cause and fix |
| --- | --- |
| Audiveris: *Too large image … (vs 20,000,000 max)* | a PDF with a huge page size (common for photos turned into PDF). The script makes it to a normal size first; in the Audiveris window, open the picture instead of the PDF |
| Photo taken sideways: almost nothing recognized | `--rotate 90` or `--rotate 270` |
| Pencil marks, shadows: many measures listed | `--clean` |
| `1=` is wrong, the staff shows D♯ instead of E♭ | the key signature was misread: run again with `--key` |
| Whole lines of measures missing | Audiveris missed a staff (shadow, curved page): retake the picture, or add the staff in Audiveris |
| *Audiveris wrote no MusicXML* | nothing was recognized: open the picture in Audiveris to see why (resolution, contrast) |
| A `.mid` file is greyed out in *File → Open* | MIDI is opened with *File → Import → MIDI…* |

## Without the script

The same steps by hand: in Audiveris *File → Input…* the picture, *Book → Transcribe Book*, check, *Book → Export
Book* (MusicXML). Open the `.mxl` in MuseScore and *File → Export → MIDI*. In TuxGuzheng *File → Import → MIDI…*,
then *Track → Properties → Notation: Guzheng (Jianpu)* and a guzheng tuning, and *File → Save As…*.

## The scripts

| File | Does |
| --- | --- |
| [misc/omr2tg.sh](https://github.com/HHChuang/tuxguzheng/blob/master/misc/omr2tg.sh) | the whole chain; compiles the two converters below against the TuxGuzheng jars |
| [misc/omr/MusicXmlToMidi.java](https://github.com/HHChuang/tuxguzheng/blob/master/misc/omr/MusicXmlToMidi.java) | MusicXML (one or several files) → MIDI, and the list of measures that do not fit |
| [misc/omr/MidiToGuzhengTg.java](https://github.com/HHChuang/tuxguzheng/blob/master/misc/omr/MidiToGuzhengTg.java) | MIDI → `.tg`, each track a guzheng in jianpu (TuxGuzheng's MIDI reader, tuning suggestion and string allocation) |

Opening MusicXML directly in TuxGuzheng would keep more of the score (repeats, key changes, titles): planned,
[#5](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md).
