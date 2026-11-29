# Embedding in Another Site

The public part of Firefly QSL, where people search for their callsign and
download their card, can be embedded in another website with an
`<iframe>`. People can get their QSL card without leaving your club
website or your QRZ.com page.

![Firefly QSL embedded in a club website](img/embed-example.png)

## Example

```html
<iframe src="https://example.com/qsl/"
  sandbox="allow-forms allow-scripts allow-same-origin allow-downloads allow-modals"
  width="1000" height="700" style="border: 0;"
  title="Get your QSL card"></iframe>
```

Change `src` to the address of your Firefly QSL install, and change
`width` and `height` to fit the page. The layout adjusts to the width it
is given.

## The sandbox Attribute

The `sandbox` attribute is optional. If you use it, it must list
everything Firefly QSL needs, or parts of it stop working inside the
frame:

| Value | Needed for |
|-------|------------|
| `allow-forms` | The callsign search and the QSO selection |
| `allow-scripts` | Form checks and the theme switch |
| `allow-modals` | The message when no QSOs, or too many, are ticked |
| `allow-same-origin` | Remembering the light or dark theme choice |
| `allow-downloads` | The **Download Image for Printing** button |

!!! warning "sandbox=\"allow-downloads\" on its own doesn't work"
    Older instructions used `sandbox="allow-downloads"` by itself. That
    blocks the callsign search, so nobody can get to their card. Use the
    full list above, or leave `sandbox` off.

## Choosing Which Sites Can Embed It

By default any site can embed the public pages. To allow only certain
sites, set `$embed_allowed_sites` in the [configuration](configs.md):

```php
$embed_allowed_sites = "https://www.qrz.com https://example.org";
```

| Setting | Effect |
|---------|--------|
| `"*"` | Any site can embed the public pages (the default) |
| `"https://www.qrz.com https://example.org"` | Only the sites listed. Separate them with spaces or commas |
| `"https://*.example.org"` | Any subdomain of `example.org` |
| `""` | No other site can embed them |

A site that isn't allowed shows an empty frame or a browser error where
Firefly QSL would be.

## What Can't Be Embedded

Only the public pages can be embedded. The login page, the log loader, the
Card Designer and the ADIF export refuse to be shown in a frame on another
site, whatever `$embed_allowed_sites` says. When Firefly QSL is embedded,
the menu (☰) is hidden, because its pages can't open there.

To load logs or change the card, open Firefly QSL directly in the browser.
