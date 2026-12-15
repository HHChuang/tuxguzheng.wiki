# Printing and PDF

## From the app

*File → Print* (⌘P) opens one window with the options on the left and a **preview** of the pages on the
right. The preview follows every change of the options; ◀ ▶ turn the pages. Then:

| Button | Does |
| --- | --- |
| **Print...** | opens the printer window and prints these pages |
| **Export PDF...** | saves these pages as a PDF; the file name and folder start as the `.tg` file (`molihua.tg` → `molihua.pdf`, in the same folder) |
| **Cancel** | closes the window |

**The PDF follows the `.tg` file:** saving `song.tg` makes its PDF again, where it was last exported (any
folder; else `song.pdf` next to it), with the options it was exported with (kept inside the PDF). The next
*Export PDF* of the piece also starts in that folder. Useful for a PDF linked elsewhere, e.g. in
[Zotero](Zotero).

There is no separate *Print Preview* any more: the preview is in the print window. A shortcut or toolbar
button set to *Print Preview* opens the print window.

*File → Export → Export PDF* opens the same options (with the preview and an **OK** button), after the file
name. Its file name also starts as the `.tg` file. If you use **PDF → Save as PDF** in the macOS printer window
instead, macOS suggests the name of the `.tg` file too, but chooses the folder itself.

The options start as in the editor (the *View* menu): the same notation display, chord names and diagrams, compact layout, string setting, instrument
names, jianpu numbering and red notes outside the tuning, all tracks when the editor shows all tracks, and in
colour unless you tick *Black and white*. Change them for this print only; the editor is not changed.

<img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/print-options.png" alt="The print and PDF options window: track, range, zoom, notation display, chord names and diagrams, black and white, compact, string setting, instrument names and jianpu numbering" width="520">

*The options window on macOS (picture from before the preview was added). Here the editor shows all tracks, staff and jianpu, no chord names and fixed
do, so the options start the same way.*

| Option | Effect |
| --- | --- |
| Track / range | one track or all, measures from ... to ... |
| **Notation display** | staff only, jianpu (guzheng) / tablature only, or both |
| Score / Tablature / Chord name / Chord diagram | TuxGuitar's usual options |
| Black and white, Compact | TuxGuitar's usual options |
| **Print string setting of guzheng tracks** | open strings at the top; next to it, how: *As the Notation* (small grand staff (70%) on staff sheets, jianpu on jianpu-only sheets), *Staff Only*, *Jianpu Only* or *Staff + Jianpu* |
| **Print instrument names left of the lines** | the instrument before each line. First line: the track name, or `Guzheng` for a guzheng with its default name ("Track 1"); other instruments with a default name show their sound. Next lines: `Zheng` for a guzheng, the start of the name for others (`Recorder` → `Reco.`) |
| **Jianpu Numbering (Guzheng)** | which note is `1`: *Movable Do (首調)* (key of the piece), *Fixed Do (固定調)* (`1` = C) or the key of the guzheng tuning; by default as in the View menu. See [Jianpu Notation](Jianpu-Notation#how-the-numbers-are-computed) |

Guzheng sheets are laid out compactly: both hands together line by line, each line only as high as its
notes need, about 3 to 6 measures per line (see [Jianpu Notation](Jianpu-Notation#layout)). On staff
sheets the staves share the room between them, as on printed scores (see [Ensemble Score](Ensemble-Score)). Example
PDFs: [staff + jianpu](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/molihua-two-tracks-both.pdf),
[jianpu](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/molihua-two-tracks-jianpu.pdf),
[staff](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/molihua-two-tracks-staff.pdf).

## Several instruments (full score)

See also [Ensemble Score](Ensemble-Score) for printing only one instrument's part.

When you print all the tracks of a song that has a guzheng track, the instruments are printed together, line
by line, as a full score: each instrument has its rows (a guzheng right hand and left hand joined by a
brace), its name on the left (see the instrument names option), and a system line joins them. On jianpu
sheets the guzheng is in jianpu and the instruments without frets (violin, flute, ...) are written on a
staff only (no tablature, also on screen); on staff + jianpu sheets they appear once, with the staves. When you print a single track, or a song
without a guzheng track, the instruments are printed one after the other, as in TuxGuitar.

Example: [mononoke-hime-jianpu.pdf](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/mononoke-hime-jianpu.pdf)
(violin and guzheng).

## From the command line

After building (see [Installation](Installation)), you can export any `.tg` file without opening the app:

```sh
misc/guzheng-pdf-export.sh song.tg song.pdf                    # staff + jianpu (default)
misc/guzheng-pdf-export.sh song.tg song-jianpu.pdf --display jianpu
misc/guzheng-pdf-export.sh song.tg song-staff.pdf  --display staff
```

| Option | Effect |
| --- | --- |
| `--display both\|staff\|jianpu` | what to show (default `both`) |
| `--track N` | only track N (1 = first) |
| `--color` | keep colours (default: black and white) |
| `--no-string-setting` | leave out the 定弦 |
| `--string-setting staff\|jianpu\|both` | the 定弦 on a grand staff, in jianpu, or both (default: as the notation) |
| `--no-instrument-name` | leave out the instrument names |
| `--numbering movable\|fixed\|tuning` | which note is jianpu `1`: the key of the piece (首調, default), C (固定調), or the key of the guzheng tuning |

On screen, *View → Layout → Show Instrument Names (Page Layout)* writes the names left of the lines in the
page layout (off by default).

On Linux or Windows, set `TUXGUITAR_HOME` to the folder of the built application (the one that contains
`lib/` and `share/`).

## Han characters and kana in PDF (CJK fonts)

The standard PDF fonts cover only Latin letters. For the `定弦` label and titles such as 袖夢 or
もののけ姫, TuxGuzheng embeds a CJK font (a font with Han characters and kana) found on the computer:

| System | Fonts tried |
| --- | --- |
| macOS | Arial Unicode, Hiragino Sans GB, Songti |
| Windows | Microsoft YaHei, Microsoft JhengHei, SimSun, MingLiU, Arial Unicode |
| Linux / FreeBSD | WenQuanYi Micro Hei / Zen Hei, AR PL UMing, Droid Sans Fallback |

To use another font, set the `TUXGUITAR_PDF_FONT` environment variable (or the `tuxguitar.pdf.font` Java
property) to its file. A `.ttc` file needs the font index after a comma: `/path/font.ttc,0`. Fonts that do
not allow embedding are skipped.

If no CJK font is found, these characters are left out of the PDF.
