# Left Hand

Guzheng sheets often have the **right hand** on top and the **left hand** below, joined by a brace. On
staff sheets the left hand uses a bass staff (a grand staff); on jianpu sheets it is a second jianpu row.
TuxGuzheng writes the left hand in a **left-hand track** just below the guzheng track:

| | Left-hand track |
| --- | --- |
| Staff | **grand staff**: right hand treble, left hand bass, brace |
| Jianpu | two rows joined by a brace |
| Screen and print | both tracks shown together, line by line |
| Hide | mute it to silence it; on screen and in print both hands are always shown together |

The jianpu shows voice 1 of each track. Voice 2 is still a normal TuxGuitar voice (it plays and shows on the
staff), but it is not written in the jianpu.

## Left-hand track

![Two tracks, staff](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/molihua-two-tracks-staff.png)

### Create it

1. Select the guzheng track (its notation must be **Guzheng (Jianpu)**).
2. *Track → Add Guzheng Left Hand Track*. This creates a new track **just below** with:
   - the same tuning, sound and key signatures;
   - empty measures in **bass clef**;
   - the notation **Guzheng Left Hand (Jianpu, with the track above)**;
   - the name "<track name> - left hand".
3. Enter the left-hand notes in the new track, as usual (see [Entering Notes](Entering-Notes)): in the
   guzheng view they are purple.

You can also turn an existing track into a left-hand track. Move it just below the guzheng track, then set
*Track → Properties → Notation* to **Guzheng Left Hand**. Set its clef to bass in *Composition → Clef*.

### How it is shown

- **Screen (editing):** selecting either hand shows both, as in print. Multitrack is not needed. The right
  hand line is on top with the left-hand line just below, joined by a brace and a system line at the start
  of each line. `1=D` and the tempo are written once, above the right hand. The time signature is on both.
  Click a note in either line to edit that hand; the guzheng techniques (sidebar and *Effects* menu) work on
  left-hand notes too. The caret shows which hand you are editing.
- **Staff and jianpu:** on screen and in print, the order is right-hand staff, left-hand staff (a grand staff),
  then right-hand jianpu, left-hand jianpu, as on guzheng sheets.
- **Spacing:** the left-hand row follows the right-hand row closely and has no measure numbers of its own.
  The notes of both hands are placed on one timeline, so a left-hand note is right under the right-hand notes
  sounding with it, beat by beat.
  A row for lyrics is kept only when the track has lyrics.
- **Print / PDF:** the two tracks are printed together, line by line, with the same measures on each line
  and bar lines aligned. The string setting (定弦) is printed once. Printing either track alone (track
  option in the dialog) also prints the pair.
- **Pairing rule:** a **Guzheng Left Hand** track pairs with the guzheng track **just above** it. If you move
  it elsewhere, it is shown as a separate jianpu track.

![Two tracks, jianpu](https://github.com/HHChuang/tuxguzheng/raw/master/docs/guzheng/molihua-two-tracks-jianpu.png)

## Arpeggios (琶音)

Select the chord and choose *Beat → Upstroke (brush)* or *Downstroke (brush)*. In jianpu the chord gets a
wavy line on its left, as on printed guzheng sheets. On the staff it keeps TuxGuitar's arrow. The stroke
also plays the chord as an arpeggio.

## Examples

| File | Left hand |
| --- | --- |
| [molihua-two-tracks.tg](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/molihua-two-tracks.tg) | left-hand track |
| [mononoke-hime.tg](https://github.com/HHChuang/tuxguzheng/blob/master/docs/guzheng/mononoke-hime.tg) | left-hand track, with a violin (full score) |

In *molihua-two-tracks.tg* the left hand is simple: two-note chords (`1̣ 5̣`, `6̣ 3`, `5̣ 2`) under the melody,
arpeggiated in measures 4, 8, 12 and 16.
