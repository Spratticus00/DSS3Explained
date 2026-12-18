# Divine Service, Setting Three — Explained

An interactive guide to Divine Service, Setting Three (Lutheran Service Book, pages 184–202). Red **+** buttons sit beside parts of each page; tapping one opens a zoomed-in close-up of that area with an explanation.

- **Desktop** shows the two-page spreads.
- **Phones and upright tablets** show one page at a time (turning a phone sideways switches to the two-page spreads).

## Files

| File | What it is |
|---|---|
| `index.html` | The whole site: layout, page turning, popups and the editor |
| `blowups.json` | Every blowup: its page, box, "+" position, title and explanation |
| `verses.json` | Passage text typed for each Bible reference, shown on hover (desktop) |
| `spread1.svg` … `spread10.svg` | The ten two-page spreads (vector, from the original PDF) |

On a computer with a mouse, hovering over a Bible reference printed on the pages shows the passage typed for it (references with no text show nothing).

Box and "+" positions in `blowups.json` are stored as fractions of the two-page spread (0 to 1 across, 0 to 1 down), so they land in exactly the same place at every screen size and in both layouts.

## Editing

The master copy is edited on Claude and copied here. To edit a draft here instead:

1. Open the site with `?edit` at the end of the address, for example `https://spratticus00.github.io/DSS3Explained/?edit`.
2. Choose **Edit**. Draw new boxes with **New blowup**, drag boxes, corners and "+" icons, and write titles and explanations. Changes are kept as a draft in that browser only.
3. To publish, choose **Copy all**. On GitHub, open `blowups.json`, choose the pencil (Edit), select everything, paste, and commit. The live site updates within a minute or two.

**Discard draft** returns the editor to what is currently published.
