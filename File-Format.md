# File Format

TuxGuzheng saves the TuxGuitar 2.x `.tg` format: a zip file with `content.xml` and `version.txt`. It adds a
few optional attributes and elements (all ignored by TuxGuitar). The main one is:

```xml
<TGTrack notation="guzheng"> ... </TGTrack>
```

- With `notation="guzheng"`, the track is shown in jianpu.
- With `notation="guzheng-left-hand"`, the track is the left hand of the guzheng track just above it: also
  shown in jianpu, joined by a brace and printed together with it.
- Without it, or in TuxGuitar, the track is shown as normal tablature. The file still opens, with nothing
  lost.

Everything else uses standard TuxGuitar data:

| Guzheng | Stored as |
| --- | --- |
| Tuning, your own scale | the track strings (`<TGString>`), string 1 = highest |
| Tuning change in the piece (定弦) | `<guzhengTuning>86 83 81 ...</guzhengTuning>` in the measure where it changes: the open strings, string 1 first. TuxGuitar ignores it. |
| Symbol table (符號表) | `<guzhengSymbols>` after the tracks: `<symbol technique="flow" text="※" position="before" source="《…》"/>` for each row that is not the built-in symbol (or has a source). `technique` is a fingering key (`tuo1`, `mo3`, …) or `glissandoUp`, `glissandoDown`, `flow`, `flowMark`, `tremolo`, `accent`, `harmonic`; `position` is `above`, `before` or `after`. TuxGuitar ignores it. |
| Key (`1=D`) | the measure's key signature |
| Right hand / left hand | a left-hand track (`notation="guzheng-left-hand"`, usually bass clef) |
| Arpeggio (琶音) | beat stroke (`<stroke direction="up" .../>`) |
| Tremolo (搖指) | note effect tremolo picking |

The XML schema used by the tests is `common/TuxGuitar-lib/src/test/resources/tuxguitar_20.xsd`.
