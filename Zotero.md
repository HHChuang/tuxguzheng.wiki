# Scores in Zotero

Keep your scores in [Zotero](https://www.zotero.org) next to your other material, and have Zotero show the
**current** version of a piece after you change the `.tg` file.

The trick: Zotero **links** to the PDF, it does not keep its own copy. The PDF stays where you exported it
(for example in iCloud Drive), and **saving the `.tg` file makes the PDF again** at the same place. Zotero
then opens the new version.

```
iCloud Drive/Guzheng/molihua.tg  ──save (⌘S)──▶  iCloud Drive/Guzheng/molihua.pdf  ◀──linked── Zotero
```

## Set up a piece (once)

1. Save the `.tg` file in a folder of iCloud Drive, e.g. `iCloud Drive/Guzheng/`.
2. In TuxGuzheng: *File → Print → Export PDF...*. The name starts as the `.tg` file (`molihua.tg` →
   `molihua.pdf`). Save it in any folder, e.g. `iCloud Drive/Guzheng/PDF/`: TuxGuzheng remembers where
   (the next *Export PDF* of this piece starts there too).
3. In Zotero, select the item for the piece (or make one: *New Item → Musical Score*), then
   **Add Attachment → Link to File...** and choose `molihua.pdf`.

Do not drag the PDF into Zotero: that stores a **copy** in Zotero's own folder, and the copy never changes.

## After changing the piece

Just save (*File → Save*, ⌘S). TuxGuzheng makes the PDF again where you last exported it (or `molihua.pdf`
next to `molihua.tg`), if it is there,
a moment after saving, **with the options you chose for it** (notation, string setting, colour, tracks, zoom
...: they are kept inside the PDF). A PDF of the whole piece stays the whole piece when you add or remove
measures. Zotero shows the new version the next time you open it.

- To change the options of the PDF: *File → Print → Export PDF...* once more, with the new options, over the old PDF.
- A PDF made before this (or by another program) is made with the options of the *View* menu, as the print
  window starts.
- No PDF there: nothing is made. Delete the PDF to stop the updates.
- The place is remembered for the `.tg` file at its place: after moving or renaming the `.tg`, export the PDF once again.

PDFs of files changed outside TuxGuzheng can be updated from Terminal (only the pieces changed since their
last PDF):

```sh
cd ~/Library/Mobile\ Documents/com~apple~CloudDocs/Guzheng
for f in *.tg; do
  [ "$f" -nt "${f%.tg}.pdf" ] && ~/Research/tuxguzheng/misc/guzheng-pdf-export.sh "$f" "${f%.tg}.pdf" --display jianpu --color
done
```

(`~/Library/Mobile Documents/com~apple~CloudDocs` is iCloud Drive. For the options see
[Printing and PDF](Printing-and-PDF#from-the-command-line).)

## Good to know

| | |
| --- | --- |
| **Zotero storage** | a linked PDF is **not** uploaded to Zotero Storage and does not use its quota: only the item and the path to the file are synced. The PDF uses your iCloud space |
| **Several Macs** | *Settings → Advanced → Files and Folders → Linked Attachment Base Directory*: choose the iCloud folder. The links are then kept relative to it and work on every Mac |
| **Highlights and notes in Zotero** | Zotero keeps them by their place on the page. When the layout changes (measures move to another line), they no longer point at the right spot |
| **Zotero on iPhone / iPad** | cannot open linked files. Open the PDF from the *Files* app (iCloud Drive) instead |
| **iCloud "Optimize Mac Storage"** | a file may be in iCloud only; it is downloaded when opened or exported, which can take a moment |
| **Moving or renaming** | if you move or rename the PDF, the Zotero link breaks: choose the file again (*Show File* tells you it is missing) |
