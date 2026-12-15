# Guzheng Notation and Techniques

Guzheng music is usually written in **jianpu (簡譜)**, with marks for the playing techniques. This page
explains the marks you find on printed guzheng sheets (for example 劉樂 (ㄩㄝˋ)'s 《袖夢》[^xiumeng]), and how each one is
entered and shown in TuxGuzheng.

![Mo Li Hua with fingering, slide and glissando marks](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/molihua-two-tracks-jianpu.png)

[^xiumeng]: 劉樂《袖夢》, a printed guzheng score, used as a model for the layout and the shape of the marks.

## Summary

### Copying a printed score: notes, rhythm and layout

What to do in TuxGuzheng for each thing you see on the sheet. Keys are for macOS (Windows/Linux: `Alt` for `⌥`,
`Ctrl` for `⌘`); see [Entering Notes](Entering-Notes) for all the ways to enter notes.

**You don't write these:** octave dots, `#` / `b`, the lines under the digits, the dashes of long notes and the
stacking of chords are drawn from the notes you enter. Notes not on an open string of the tuning are shown
in red ([Tunings](Tunings-and-String-Setting)).

| On the sheet | What to do |
| --- | --- |
| `1=D` | *Composition → Key Signature* (2 sharps for `1=D`), and a guzheng tuning in that key ([Tunings](Tunings-and-String-Setting)) |
| 定弦: `6 2 4 5 6 1 2 3 …` | choose the tuning; to move a string, see [Tunings](Tunings-and-String-Setting) |
| `2/4`, `6/8`, and changes in the piece | *Composition → Time Signature* |
| `♩=64` | *Composition → Tempo* |
| a digit `1`–`7` | click its string in the guzheng view (right-click for a pressed note), or `↑` `↓` to the string and `0` |
| one line under it (eighth), two (16th), three (32nd); `5 –` (half) | `⌥4`, `⌥5`, `⌥6`; `⌥2` half, `⌥1` whole, `⌥3` quarter, before entering the note |
| `3·` dotted | `*` |
| `0` rest | `r` |
| digits stacked (chord) | click several strings on the same beat |
| arc over two same digits (tie) | `l` on the second note |
| arc over different digits (slur, phrase) | not possible yet |
| `‖:` `:‖` repeats | *Composition → Open Repeat* / *Close Repeat* |
| 【一】, "夢", 流動地, 慢起, rit. | *Marker → Add Marker* (section titles), or the `T` button in the sidebar (text) |
| `pp` … `ff`, hairpins | not written yet (the note velocity only changes the playback) |
| two rows joined by `{` (right hand, left hand) | add a left-hand track: [Left Hand](Left-Hand) |

### Basic fingerings 

![The 10 basic fingerings in Mo Li Hua: 托 劈 抹 挑 勾 剔 打 摘 大撮 小撮](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/fingering-symbols.png)

| Symbol | Technique | In jianpu | Finger, direction |
| :---: | --- | :---: | --- |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-tuo.png" alt="托" height="23"> | 托 | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/tuo.png" alt="托" height="35"> | thumb, outward |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-pi.png" alt="劈" height="24"> | 劈 (ㄆㄧ) | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/pi.png" alt="劈" height="36"> | thumb, inward |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-mo.png" alt="抹" height="23"> | 抹 (ㄇㄛˇ) | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/mo.png" alt="抹" height="36"> | index finger, inward |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-tiao.png" alt="挑" height="23"> | 挑 (ㄊㄧㄠˇ) | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/tiao.png" alt="挑" height="36"> | index finger, outward |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-gou.png" alt="勾" height="18"> | 勾 | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/gou.png" alt="勾" height="34"> | middle finger, inward |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-ti.png" alt="剔" height="19"> | 剔 (ㄊㄧ) | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/ti.png" alt="剔" height="34"> | middle finger, outward |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-da.png" alt="打" height="25"> | 打 | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/da.png" alt="打" height="36"> | ring finger, inward |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-zhai.png" alt="摘" height="25"> | 摘 | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/zhai.png" alt="摘" height="36"> | ring finger, outward |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-dacuo.png" alt="大撮" height="22"> | 大撮 (ㄘㄨㄛ) | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/dacuo.png" alt="大撮" height="62"> | thumb outward + middle finger inward together (octave) |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-xiaocuo.png" alt="小撮" height="24"> | 小撮 | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/xiaocuo.png" alt="小撮" height="56"> | thumb outward + index finger inward together |

Symbols follow the commonly used tables[^symbols] and printed scores such as 《袖夢》. Books differ
in details (e.g. `—` for 托, `×` for 打): to write a book's own symbols, change them in the score's
[symbol table](#your-own-symbols-符號表). The built-in ones are defined in one place (`TGGuzhengTechniques`,
`TGJianpu.paintFingeringShape`). Less common fingerings in those tables (反撮 (ㄘㄨㄛ), 反小撮, little finger 撥 / 彈,
四指輪, 三指輪) are not included.

[^symbols]: 古箏指法符號說明 / 古箏演奏指法符號表, collected in [古箏"符號大全"](https://www.sohu.com/a/313156591_280453) (sohu.com).

### Advanced techniques 

| Mark | Technique | In jianpu | How to write it |
| :---: | --- | :---: | --- |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-tremolo.png" alt="搖指" height="24"> | 搖指 tremolo | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/tremolo.png" alt="搖指" height="24"> | select the note, then `///` in the sidebar (or *Effects → 搖指 Tremolo…*); it plays |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-roll.png" alt="輪指" height="25"> | 輪指 finger roll | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/roll.png" alt="輪指" height="36"> | select the note, then the `+` button (or *Effects → 輪指 Finger roll*) |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-arpeggio.png" alt="琶音" height="64"> | 琶(ㄆㄚˊ)音 arpeggio | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/arpeggio.png" alt="琶音" height="52"> | select the chord, then `≀` (or *Effects → Arpeggio…*); it plays as an arpeggio |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-gliss-up.png" alt="刮奏 up" height="30"> <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-gliss-down.png" alt="刮奏 down" height="30"> | 刮奏 glissando up / down | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/gliss-up.png" alt="刮奏 up" height="26"> <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/gliss-down.png" alt="刮奏 down" height="26"> | select the note it starts from, then `↗` or `↘`: the arrow goes to the next note. Not played yet |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-flow.png" alt="流水 *" height="23"><br><img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-flow-mark.png" alt="流水 mark" height="30"> | 流水 flowing water | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-flow.png" alt="流水 *" height="23"><br><img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/flow-mark.png" alt="流水 mark" height="37"><br><img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/flow-mark-digits.png" alt="流水 mark with digits" height="38"> | select the note the run lands on, then:<br>`*`: written `*` before the note<br>the button with the mark: written at the upper left of the note. Its dialog can write jianpu digits at the top of the mark instead of the `*`, for how far the run goes: `3'4'` is 3̇4̇<br>Not played yet<br>**Planned ([#17](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng-issues.md)):** 流水 as the `*` only, from one button without a dialog, and also on a rest `0` (a run on its own, not landing on a note) |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-slide-up.png" alt="上滑音" height="30"><br><img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-slide-up-hook.png" alt="上滑音 hook" height="30"> | 上滑音 slide up | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/slide-up.png" alt="上滑音" height="28"><br><img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/slide-up-hook.png" alt="上滑音 hook" height="26"> | select the note, then `⤴` → *Slide up* and the target note ([dialog below](#the-按音--滑音-dialog)). In the dialog, choose the curved arrow (usual) or the hook (`5⤴`). It plays |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-slide-down.png" alt="下滑音" height="22"> | 下滑音 slide down | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/slide-down.png" alt="下滑音" height="26"> | select the note, then `⤴` → *Bend editor…*; it plays |
| — | 按音 press note | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/press.png" alt="按音" height="22"> | select the note, then `⤴` → *Press note* and the target note: written as the pitch you hear; it plays |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-vibrato.png" alt="顫音" height="13"> | 顫(ㄔㄢˋ)音 / 揉弦 vibrato | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/vibrato.png" alt="顫音" height="33"> | select the note, then the button with the wavy line (or *Effects → 顫音 / 揉弦 Vibrato*); it plays |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-accent.png" alt="重音" height="20"> | 重(ㄓㄨㄥˋ)音 accent | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/accent.png" alt="重音" height="34"> | select the note, then `>` (or *Effects → Accent*) |
| <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/symbol-harmonic.png" alt="泛音" height="21"> | 泛音 harmonic | <img src="https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/marks/harmonic.png" alt="泛音" height="35"> | select the note, then `○` (or *Effects → Harmonic…*); it plays |
| — | 倚音 grace note | — | select the note, then `♪` (or *Effects → Grace note…*); it plays, not drawn in the jianpu yet |
| — | 掃(ㄙㄠˇ)搖 sweep tremolo | — | not possible yet |

#### The 按音 / 滑音 dialog

Select the note(s), then `⤴` in the sidebar (or *Effects → Press note, slide (bend)…*):

| Field | |
| --- | --- |
| Type | 上滑音 (pluck, then press up to the target) · 回滑音 (up and back) · 按音 (pressed to the target before plucking) |
| Target note | a jianpu digit in the key: `3`, `#4`, `b7` … The note is pressed up to the next such note above it, e.g. `2` → `3` = 2 semitones, `3` → `4` = 1 semitone. The dialog shows the note it starts from, and suggests the next degree. |
| Write the target note in the jianpu | on: the small target digit after the arrow · off: the arrow alone |
| How a slide up is written | curved arrow rising from the bottom right of the note (usual) · hook turning up (`5⤴`) |
| Bend editor… | for 下滑音 and other shapes |
| Clean | removes the slide / press |

The slide is stored as a bend (so it plays) plus the attribute `guzhengSlideTarget="show"` when the target is
written.

## Your own symbols (符號表)

Books do not agree on symbols: one writes 刮奏 as an arrow, another as a zigzag. Each score has its own
**symbol table**, so a piece copied from a book can use that book's symbols.

*Effects → Guzheng Symbols…* shows one row per technique:

| Column | |
| --- | --- |
| Built-in | the symbol TuxGuzheng draws when you type nothing |
| Symbol | what to write instead: any characters, e.g. `※`, `托`, `搖`. Empty = built-in |
| Where | *Usual place* (where the built-in symbol goes), *Above*, *Before* or *After* the digit |
| Source | free note: the book, page or teacher the symbol comes from |

The jianpu, the sidebar buttons and the Effects menu all show the score's symbols.

- **A new score** starts with a copy of *your default table*. Changing your default later does not change scores
  you already made.
- **Save as my default** makes the table in the dialog your default for new scores.
- **Use my default table** copies your default into this score (e.g. for a score made before you had one).
- **All built-in** empties every row.

The table covers the right-hand fingerings, 搖指, 刮奏 up / down, both 流水, 重音, 泛音 and 顫音. Slides (按音 / 滑音)
and 琶音 are lines, not single symbols, and keep their built-in drawing. Typed symbols come from a font: shapes
such as 大撮 (└ with ⌒ inside) look best as built-in ones.

## Switching between guzheng techniques and guitar effects

TuxGuzheng starts with the **guzheng techniques**. Two places switch between them and TuxGuitar's guitar
effects (the choice is shared and saved):

- the **Guzheng** button at the top of the **Effects** section of the left sidebar (checked = guzheng);
- *Beat → Effects → Guzheng Techniques* in the menu.

**Left sidebar, guzheng mode:** the Effects section shows one button per technique, labelled with its symbol
(hover for the full name):

| Row | Buttons (symbol = technique) |
| --- | --- |
| 1 | **Guzheng** switch · **Out** (弦外 notes in red) |
| 2 | 托 · 劈 · 抹 · 挑 · 勾 (each button shows the symbol, as in the tables above) |
| 3 | 剔 · 打 · 摘 · 大撮 · 小撮 |
| 4 | `///` 搖指 · 輪指 · `↗` 刮奏 up · `↘` 刮奏 down · `*` 流水 |
| 5 | 流水 with the mark · `⤴` 按音 / 滑音 · 顫音 · `≀` 琶音 · `○` 泛音 |
| 6 | `♪` 倚音 · `>` 重音 · `▾` 斷音 · `l.v.` 延音 · `T` text (慢起, rit., section titles) |

When a score has its own [symbol table](#your-own-symbols-符號表), the buttons show its symbols.

The guitar **Beat** section (chord diagrams, pick strokes) is hidden in guzheng mode: 琶音 and text are in
the guzheng buttons. Unchecking 古箏 brings back the guitar effect icons and the Beat section.

**Menu:** the whole Effects menu switches too. Every item has its symbol and its name in Chinese and English,
e.g. *托 (thumb, outward)* with the 托 symbol. The choice is saved in your settings. Switch back the same way to get the guitar effects
(slide, hammer-on, palm mute, ...).

In guzheng mode the Effects menu contains:

| Group | Items |
| --- | --- |
| Basic fingerings | *Basic Fingerings* ▸ 托 劈 抹 挑 勾 剔 打 摘 大撮 小撮 |
| Advanced techniques | 搖指 · 輪指 · 刮奏 up / down · 流水 (`*`, or the mark) · 按音 / 滑音 · 顫音 / 揉弦 · 琶音 · 泛音 · 倚音 · 重音 |
| Other | 斷音 · 延音 |
| Symbols | *Guzheng Symbols…*: the score's [symbol table](#your-own-symbols-符號表) |

Select one or more notes, then choose the technique. Choosing it again removes it, and *Edit → Undo*
works. A note has at most one fingering and one glissando (↗, ↘ or one of the two 流水).

## How techniques are stored

| Technique | Stored as | Plays |
| --- | --- | --- |
| Fingering 托 抹 勾 … | note attribute `guzhengFingering="tuo1"` (`mo3`, `gou1`, …) | no (it is how to pluck) |
| 刮奏 | note attribute `guzhengGlissando="up"` / `"down"` | not yet |
| 流水 | note attribute `guzhengGlissando="flow"` (written `*`) or `"flowMark"` (written with the mark) on the note it lands on | not yet |
| 輪指 | note attribute `guzhengRoll="true"` | not yet |
| 按音, 滑音 | bend, + `guzhengSlideTarget="show"` when the target note is written | yes |
| 顫音 | vibrato | yes |
| 搖指 | tremolo picking | yes |
| 琶音 | beat stroke | yes |
| Symbol table (符號表) | `<guzhengSymbols>` at the end of the song: one `<symbol technique="flow" text="※" position="before" source="…"/>` per changed row | — |

TuxGuitar ignores the guzheng attributes, so the files still open there (without the fingering and
glissando marks). See [File Format](File-Format).

## Staff sheets

On the staff, bends, vibrato, tremolo, arpeggio, accents and harmonics use TuxGuitar's usual staff marks.
Fingering and glissando marks are drawn in the jianpu only for now.
