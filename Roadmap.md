# Roadmap

Planned work is tracked locally in [docs/guzheng-issues.md](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md): one checkbox line per issue, with the
details and the links to the code. This page is a short overview. In the source code, planned
work is marked with `TODO(guzheng)`.

## Planned

### Notation and display

- [#1](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) Left hand only where it is needed (a range of measures)
- [#7](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) Slides, bends and grace notes in jianpu
- [#8](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) More guzheng marks: zigzag glissando, glissando and 流水 playback, 掃搖, fingering on the staff
- [#17](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) 流水 as the `*` only, also on a rest `0`
- [#9](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) Slurs, phrase marks and dynamics; time signature changes inside a line

### Input

- [#2](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) Type jianpu as text
- [#3](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) Type jianpu digits in the editor
- [#4](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) Read a photo or scan of a jianpu sheet (OCR)
- [#5](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) Open MusicXML files
- [#6](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) Edit the score as text (LilyPond) and with the mouse, kept in sync

### Printing and interface

- [#13](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) Logo watermark on printed sheets
- [#11](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) Picture tooltips and keyboard shortcuts

### Platforms

- [#12](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) Web app (PWA) to view and play scores on iPhone

## Done

- Jianpu for guzheng tracks: three views (staff, jianpu, compare), PDF export, command-line export
- 12 standard tunings, and your own scales (Guzheng scale panel)
- String setting (定弦): grand staff on staff sheets, jianpu on jianpu sheets
- Left-hand track: grand staff (treble + bass with a brace) and jianpu rows, printed together line by line
- Arpeggio wavy line, tremolo slashes beside the digit, `1=D` only at the beginning
- Han characters and kana in PDF (song titles, 定弦)
- Guzheng techniques: Effects menu switch; the 10 fingering symbols (托 劈 抹 挑 勾 剔 打 摘 大撮 小撮); 刮奏 arrows; 按音 / 滑音 hooks
- 流水, written `*` before the note or with the mark at its upper left; your own symbol table (符號表) in each score, with a default table for new scores
- 搖指 slashes at the lower right of the digit, as on printed sheets
- 輪指 (a + with an open centre, above the digit)
- Fixed [#14](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md): in jianpu, accent drawn once, harmonic without "N.H", vibrato just above the digit
- Key signature follows the tuning; tuning changes (定弦) in the middle of a piece
- Notes outside the tuning in red (弦外)
- Jianpu numbering [#10](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md): movable do (首調), fixed do (固定調) or the key of the tuning, in the View menu, print options and `--numbering`
- Both hands together on screen as in print; compact layout (lines sized to their notes, about 3 to 6 measures,
  all the tracks of a measure on one timeline so they line up beat by beat); time signature in jianpu in the editor
- Guzheng view at the bottom of the window (green strings, notes being played)
- Instrument names left of the printed lines; close grand staff on staff sheets
- Full score with several instruments (example: もののけ姫, violin and guzheng)
- Tuning suggestions (定弦建議): standard tunings, and single strings retuned (exact search, any number of strings, up to a chosen number), with the fewest notes outside the tuning, applied with as few bridge moves as possible
- Planned work tracked locally in [docs/guzheng-issues.md](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md) (one checkbox per issue, shown in Todo Tree)
- Print and PDF options start as in the editor (not all ticked)
- [Score Recognition (OCR)](Score-Recognition): a photo, scan or PDF of a staff score to a guzheng `.tg` with Audiveris and `misc/omr2tg.sh`
- Clef, key signature and time signature spaced as on printed scores
- Easier entry: in the guzheng view left-click a string for the open note, right-click to press it (+1, +2);
  duration keys `⌥1`–`⌥7`; [Entering Notes](Entering-Notes) page with a picture for each way
