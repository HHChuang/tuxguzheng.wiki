# TuxGuzheng

**TuxGuzheng** is a fork of [TuxGuitar](https://github.com/helge17/tuxguitar) for the **guzheng (古箏)**.
You write a piece once and see it as **jianpu (簡譜, numbered notation)**, as a **staff (五線譜)**, or both
side by side. You can also play it back and export it to PDF.

<img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/molihua-first-line.png" alt="Mo Li Hua, one hand, staff and jianpu (first line)" width="520">

*[茉莉花 (Mo Li Hua)](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/molihua.tg), first line: the staff and the jianpu, aligned beat by beat.*

## What it can do

- **Jianpu for guzheng tracks**, including:
  - digits `1`–`7` with octave dots, sharps and flats
  - duration lines, dashes and dotted notes
  - rests, stacked chords and ties
  - tremolo (搖指) and arpeggio (琶音)
- **Movable do or fixed do:** `1` is the key of the piece (首調), always C (固定調), or the key of the
  guzheng tuning; only the jianpu changes, not the sound (see [Jianpu Notation](Jianpu-Notation)).
- **Guzheng techniques** from buttons in the left sidebar: right-hand fingering (托 `└`, 抹 `、`, 勾 `⌒` ...),
  搖指, 刮奏, 流水, 按音 / 滑音, 顫音 and 琶音 (see [Guzheng Notation and Techniques](Guzheng-Notation)).
- **Right and left hand:** a left-hand track gives a grand staff (treble + bass, with a brace) and a second
  jianpu row, shown together with the right hand on screen and in print.
- **All 12 keys:** a standard 21-string tuning (`1 2 3 5 6`) for each key, and **your own scales** such as
  `5 7 1 2 4`, set in one click.
- **String setting (定弦)** at the top of printed sheets: on a small grand staff for staff sheets, in jianpu
  for jianpu sheets. **Tuning changes** in the piece (定弦 marks such as `3→4 (1=G)`), with the key
  signature following the tuning. **Tuning suggestions (定弦建議):** the tuning with the fewest notes to press.
- **Notes outside the tuning in red (弦外):** the notes you have to press.
- **Guzheng view:** the strings at the bottom of the window, with the green strings and the notes being
  played. Left-click a string to add a note, right-click to press it (按音).
- **Fast entry from the keyboard:** `→` to the next note, `⌥1`–`⌥7` for the duration, number keys for pressed
  notes (see [Entering Notes](Entering-Notes)).
- **Compact sheets** as in printed guzheng scores: each line as high as its notes need, about 3 to 6
  measures per line, both hands lined up beat by beat.
- **Three views:** staff only, jianpu only, or both aligned beat by beat.
- **Ensemble scores (several instruments):** a full score with each instrument's name, the guzheng in jianpu
  and the other instruments on their staff, or one instrument's part (see [Ensemble Score](Ensemble-Score)).
- **PDF export and printing**, including titles and labels in Han characters, from the app or from the command line.

## Examples

| File | Shows |
| --- | --- |
| [molihua.tg](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/molihua.tg) | 茉莉花: guzheng right hand only, standard D tuning (the picture above) |
| [molihua-two-tracks.tg](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/molihua-two-tracks.tg) | 茉莉花: guzheng right and left hand, standard D tuning |
| [mononoke-hime.tg](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/mononoke-hime.tg) | もののけ姫: violin and guzheng in a full score (and the guzheng part alone), guzheng tuned C D E♭ G A♭; transcribed by G.H.-H. Chuang[^mononoke] |

The PDF files of all the examples are in [docs/guzheng](https://github.com/HHChuang/tuxguzheng/tree/master/docs/guzheng).

[^mononoke]: Transcribed from the ensemble score 《幽靈公主合奏版總譜 (二胡、古箏、小提琴、鋼琴)》 on [蟲蟲鋼琴譜 gangqinpu.com](http://www.gangqinpu.com/html/19472.htm). LilyPond score: [HHChuang/MusicalScorePractice](https://github.com/HHChuang/MusicalScorePractice).

## Pages

| Page | For |
| --- | --- |
| [Installation](Installation) | Build and install on macOS (other platforms: see TuxGuitar's INSTALL.md) |
| [Getting Started](Getting-Started) | Your first guzheng piece, step by step |
| [Entering Notes](Entering-Notes) | All the ways to enter notes: guzheng view, mouse, keyboard, piano; pressed notes (按音) |
| [Score Recognition (OCR)](Score-Recognition) | A photo, scan or PDF of a staff score → a guzheng `.tg` (Audiveris + `misc/omr2tg.sh`) |
| [Guzheng Notation and Techniques](Guzheng-Notation) | Summary table of guzheng marks (托 ∟, 抹 、, 勾 ⌒, 刮奏, 按音 ...) and how to enter them |
| [Jianpu Notation](Jianpu-Notation) | What is drawn and how the numbers are computed |
| [Tunings and String Setting](Tunings-and-String-Setting) | The 12 keys, your own scales, 定弦 |
| [Left Hand](Left-Hand) | Writing and showing the left-hand part, arpeggios |
| [Ensemble Score](Ensemble-Score) | Several instruments: full score, one instrument's part, instrument names |
| [Printing and PDF](Printing-and-PDF) | Print and PDF options, command-line export, CJK fonts |
| [Scores in Zotero](Zotero) | Link the PDF of a `.tg` (e.g. in iCloud Drive) in Zotero, so that it shows the current version |
| [File Format](File-Format) | What TuxGuzheng adds to `.tg` files |
| [Roadmap](Roadmap) | Planned features, and what is done |
| [Issues](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) | The list of planned work and bugs, one checkbox per issue (also in Todo Tree) |

## Compatibility with TuxGuitar

TuxGuzheng opens and saves the same `.tg` files as TuxGuitar 2.x, and the same Guitar Pro, MIDI and other
formats. The guzheng setting is an optional attribute that TuxGuitar ignores, so a TuxGuzheng file still
opens in TuxGuitar, shown as normal tablature.
