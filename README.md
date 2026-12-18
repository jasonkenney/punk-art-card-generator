# Quick & Easy Playtest Cards

A single-page web app for making printable playtest cards from a CSV file. It has 27 visual styles, from punk collage and Gamma-era playtest sheets to death metal album covers, and it can fill the art with **public-domain images from museum collections**.

> **For playtesting only.** These cards are meant for testing your own decks and designs at the kitchen table. They are not for sale and not for sanctioned play. By default every card carries a small "proxy – not for sale" mark.

---

## Features

- **CSV in, cards out.** Load a CSV file or paste one in, or add cards one at a time with a form.
- **27 styles.** Each style has several layout variations, so a deck doesn't look stamped from one template.
- **Public-domain art search.** It searches the Met, the Art Institute of Chicago, the Cleveland Museum of Art, the Rijksmuseum, Europeana and Openverse, and only returns images marked public domain or CC0.
- **Your own art.** Upload images and match them to cards by file name.
- **Per-card tweaks.** Each card can have its own style, colors, photocopy grit, art lightness, zoom and pan, or a remixed layout.
- **Color looks.** Mono, riso, sepia, blueprint, full color and others, plus a custom 3-color palette.
- **Print-ready export.** Get a PDF at true card size (2.5 × 3.5 in) on Letter or A4, or a ZIP of 300 dpi PNGs. Each card can also be saved as its own PNG.
- **Quantities.** Set `qty` in the CSV. The page shows each card once, and the PDF and PNG exports include every copy.
- **Share links.** The whole deck, styles, edits and found art are packed into one URL that rebuilds the page for anyone who opens it.

---

Visit [jasonkenney.github.io/quick-and-easy-playtest](https://jasonkenney.github.io/quick-and-easy-playtest/) to get started.

---

## How to use it

### 1. Add your cards
Use the buttons in the top bar:

| Button | What it does |
|---|---|
| **Load CSV** | Pick a `.csv` file from your computer. |
| **Paste CSV** | Opens a box where you can paste CSV text. |
| **Add a card** | Opens a form for one card. It is added to the end of the deck. |

### 2. CSV format
The first row must be the headers. Only `name` is required.

| Column | Meaning | Example |
|---|---|---|
| `name` | Card name (required) | `Lantern Wraith` |
| `cost` | Mana cost | `{2}{R}{R}` or `2RR` |
| `type` | Type line | `Creature — Spirit` |
| `text` | Rules text. Use `\n` or a line break inside quotes for new paragraphs. | `Flying` |
| `flavor` | Flavor text | `Older than the village, and twice as patient.` |
| `pt` | Power/toughness | `2/2` |
| `qty` | Number of copies in exports (default 1) | `4` |
| `art` | File name of an uploaded image to use | `wraith.jpg` |

Example:

```csv
name,cost,type,text,flavor,pt,qty
Lantern Wraith,{2}{B},Creature — Spirit,"Flying",It walks the marsh road looking for whoever put it out.,2/2,1
Harbor Fox,{R},Creature — Fox Rogue,"Haste","Quickest thief on the docks, and the only one the gulls fear.",1/1,4
Second Thoughts,{1}{U}{U},Instant,Counter target spell. Its controller draws a card.,Every bold plan has a quieter one hiding behind it.,,2
```
> CSV files can be created by sites like [Lucky Paper's List Formatter](https://luckypaper.co/resources/list-formatter/) or via pulls from Scryfall or other services.

### 3. Get some art
- **Find art** searches public-domain sources for each card, using its name and type. A confirmation dialog first lets you choose whether to replace art you uploaded, and you can stop the search part way through.
- **Upload images** adds your own pictures. A card uses the image named in its `art` column, or one whose file name matches the card name.
- For one card, open **Modify → Find** to browse results in a picker and choose the image you like.


### 4. Pick a style and look
- **Style** sets the card design for the whole deck.
- **Look** sets the color treatment (mono, riso, sepia, full color, custom 3-color and others).
- **Shuffle layouts** rerolls the layout variations across the deck.
- **Photocopy effect**, **Copier grit** and **Art lightness** control the photocopied texture. Lower the grit or raise the lightness if the art turns into a black blob.
- **Black border** and **Proxy mark** turn the outer border and the "not for sale" mark on or off.
- **Reset all styles** clears every card's own changes (style, colors, effects, zoom, pan and remixed layouts) so the whole deck follows the top-bar settings again. You can also set the top bar back to its defaults. A warning appears first, and your cards, text and art are kept.


### 5. Fine-tune single cards
Each card has a **Modify** button. In the dialog you can:
- **Remix** the card's layout
- **Find** or **upload** art for just that card
- Override the style, look, custom colors, photocopy, grit, lightness and art treatment
- **Zoom** and **pan** the art inside its frame

There is also a **PNG** button under each card to download it on its own.

### 6. Print or export
- **Download PDF** lays cards out at true size on **Letter** or **A4**, with the gap you choose (touching, or spaced for cutting).
- **PNGs (.zip)** exports every card, copies included, as 300 dpi PNG files (750 × 1050 px).

When printing the PDF, set scaling to **100% / Actual size** so the cards come out at 2.5 × 3.5 in. Sleeving each proxy in front of a real card makes it easy to shuffle.

### 7. Share your deck
**Share link** compresses the deck (cards, styles, per-card edits and found museum art) into the URL. Anyone who opens the link sees the same cards.

> **Note: Share links are LONG** so it is recommended to use a URL shortener like tinyurl.com to share links. For example: https://tinyurl.com/w5apjzzz shortens a URL with 4096 characters leading to a fully customized Lathiel, The Bounteous Dawn EDH playtest deck using multiple styles and selected public domain art. https://tinyurl.com/5n7uy632 is the same deck, but entirely in Gamma style cards.

- **Uploaded images are not included** in share links. Images pulled from the public domain art search are preserved.
- Share links point to fixed content. If you edit the deck afterwards, make a new link.

---

## Styles

Art Deco · Art Nouveau · Bauhaus · Brutalism · Chinoiserie · Cigarette card · Constructivist propaganda · Death metal album cover · Doodle sketch · Drip painting (Pollock) · Filigree · Full art: borderless · Full art: cinematic fade · Full art: screenprint · Gamma playtest · Grunge · Illuminated manuscript · Kid's crayon drawing · Movie / show poster · Pixel art (8-bit) · Playbill · Pulp comic · **Punk collage** (default) · Rubber hose · Sports card · Synthwave · Wanted poster

---

## Art sources

| Source | What it searches |
|---|---|
| The Metropolitan Museum of Art | Open Access collection (public domain) |
| Art Institute of Chicago | Public-domain artworks via IIIF |
| Cleveland Museum of Art | CC0 Open Access collection |
| Rijksmuseum | Public-domain works via the Linked Art API |
| Europeana | Items with public-domain rights statements |
| Openverse | Images marked Public Domain Mark or CC0 |

The search scores results with the card's name and type and with related words (for example "wraith" also tries "ghost" and "specter"). It prefers prints and drawings, which reproduce well, and down-ranks decorative objects such as pottery or textiles. Results are never guaranteed to suit the card, so use **Modify → Find** to choose your own.

---

## Questions or want to yell at me?

[Email Me](mailto:jason@serialprizes.com)

---

## Disclaimer

Magic: The Gathering is a trademark of Wizards of the Coast LLC. This project is not affiliated with, endorsed, sponsored or approved by Wizards of the Coast. Cards made with this tool are for personal playtesting only and must not be sold or used in sanctioned play.
