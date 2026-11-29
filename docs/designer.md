# Card Designer

Firefly QSL draws text on top of your QSL card artwork with ImageMagick.
The Card Designer is where you upload that artwork and place the worked
callsign and QSO details on it. Log in with the club callsign and password,
then choose **Card Designer** from the menu.

![The Card Designer with the example card laid out](img/designer-single.png)

The text you drag around in the designer is drawn by the server with the
same fonts and code used for real cards, so what you see is what prints.

## Two Cards

The designer has a tab for each card:

- **Single-QSO card** is used when someone prints one QSO. It must be set
  up before anyone can print cards. Until then, people who search for
  their callsign are told that cards are not available yet.
- **Multi-QSO card** is optional. When it is set up, people can put
  several QSOs on one certificate. Without it, each card holds one QSO.

## Example Cards

The `examples/` directory has a sample card design for the fictional
station Q1ABC (Questionable ARC). Use it to test an install or learn the
designer before your own artwork is ready.

| File | Use |
|------|-----|
| `q1abc-single-template.jpg` | Blank single-QSO card: upload this on the **Single-QSO card** tab |
| `q1abc-multi-template.jpg` | Blank multi-QSO card with four QSO rows: upload this on the **Multi-QSO card** tab |
| `q1abc-single-example.jpg` | What the single-QSO card looks like filled in |
| `q1abc-multi-example.jpg` | What the multi-QSO card looks like filled in |

Both cards are 1800 × 1200 pixels (6 × 4 inches at 300 DPI), which is a
good size for your own artwork too.

## Setting Up the Single-QSO Card

1. Open the **Single-QSO card** tab and upload the card image (JPEG, PNG or
   WebP). Drop the file on the page or click **Choose image**. Use the
   full-resolution artwork you want people to print. The largest upload
   the server accepts is shown on the page.

    ![The designer before an image is uploaded](img/designer-empty.png)

2. Drag fields from the **Fields** list onto the card. A tick (✓) marks the
   fields already on the card.

3. Drag each field into place. Click a field to select it and set its font,
   size, color and alignment in **Selected field**.

4. Click **Preview card** to see the card drawn with sample QSOs.

    ![Preview of the card with sample QSO data](img/designer-preview.png)

5. Click **Save layout**. Nothing is saved until you do.

### Fields

| Field | Prints |
|-------|--------|
| Worked callsign | The callsign of the station the card is for |
| Date | QSO date, `YYYY-MM-DD` |
| Time (UTC) | QSO time with a `Z` suffix, for example `14:21Z` |
| Frequency or band | Frequency in MHz when the log has one, otherwise the band |
| Frequency (MHz) | Frequency only, blank when the log has none |
| Band | Band only |
| Mode | Mode |
| RST | RST received. If the log has none, 599 for CW and 59 for everything else |
| Operator | The operator's callsign |
| Station callsign | The callsign the log was loaded under |
| QTH / location | The location entered when the log was loaded |
| Comment | The QSO's comment from the log |
| Full QSO line | Date, time, frequency or band, RST, mode, operator and QTH in one line |

Each field can be placed once per card.

### Selected Field Settings

| Setting | Use |
|---------|-----|
| Label before value | Text printed before the value, for example `RST: ` |
| Font | Every font ImageMagick has installed on the server |
| Size (px) | Text height in card pixels |
| Color | Text color |
| Alignment | Whether the X position is the text's left edge, center or right edge |
| X, Y (px) | Exact position on the card image |

**Use this style for all QSO fields** copies the font, size and color of
the selected field to every QSO field. **Remove from card** takes the field
off.

### Keyboard

With a field selected:

| Key | Action |
|-----|--------|
| Arrow keys | Move the field 1 pixel |
| Shift + arrow keys | Move the field 10 pixels |
| Delete | Remove the field from the card |

## Setting Up the Multi-QSO Card

The multi-QSO card prints the worked callsign once and one row per QSO.

![The multi-QSO card in the designer, showing faded rows](img/designer-multi.png)

1. Open the **Multi-QSO card** tab and upload the multi-QSO card image. To
   start from the single card instead, click **Copy single-QSO design**.
2. Set **Max QSOs**: the most QSOs that fit on the card (up to 20).
3. Place the fields for the *first* QSO row.
4. Set **Row spacing**: the distance in pixels from one row to the next.
   Faded copies of the first row show where the other rows will print.
5. Preview and save.

The callsign is printed once. Every other field is repeated on each row.

To stop offering multi-QSO cards, click **Turn off multi-QSO cards**.

## Fonts

The font list is every font ImageMagick can find on the server.
`check_install.php` lists them too. To add a font, install it on the
server the usual way for your operating system (on Debian, copy it to
`/usr/local/share/fonts` and run `fc-cache`) and reload the designer.
If your hosting provider doesn't let you install fonts, choose from the
ones already listed.

## Replacing the Card Image

Click **Replace image** to upload new artwork. If the new image is a
different size, the existing layout is scaled to match.

## Artwork Tips

- Leave clear space where the callsign and QSO details go. Text is drawn
  on top of the image with no background.
- 1800 × 1200 pixels prints a sharp 6 × 4 inch card at 300 DPI.
- CMYK images are converted to RGB when drawn. Save artwork as RGB to
  control the colors yourself.
- Draw a table or boxes into the artwork, as the example cards do, so the
  printed text lines up with them.
