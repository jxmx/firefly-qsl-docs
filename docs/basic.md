# Basic Use

Firefly QSL has two kinds of users:

- **The station** (the club or individual running Firefly QSL) logs in to
  load logs, set up the card and export the log.
- **Everyone else** searches for their own callsign and prints their QSL
  card. They don't need an account or a password.

## The Home Page

The home page is what everyone sees first. The left panel has the callsign
search. The right panel lists the station callsigns with QSOs loaded, the
first and last QSO dates, and the station's notes on QSLs (set with
`$qsl_page_note` in the [configuration](configs.md)).

![The Firefly QSL home page](img/home.png)

## Logging In

Pages for the station ask for a login when you open them. The login name
is the club callsign (`$club_call`) and the password is the one set in the
[configuration](configs.md).

![The login page](img/login.png)

A login lasts until you close the browser or have been idle for 2 hours.
After 10 failed logins from one address, that address must wait 15
minutes before trying again.

## The Menu

The menu button (☰) at the top right of every page opens the station's
pages:

![The menu, open](img/menu.png)

| Menu item | Page |
|-----------|------|
| Load Log | [Load an ADIF log](loading.md) |
| ADIF Export | [Download everything loaded as one ADIF file](export.md) |
| Card Designer | [Set up the QSL card](designer.md) |

Each asks for a login if you aren't logged in.

## Light and Dark Themes

The half-circle button next to the menu switches the appearance between
**Light**, **Dark** and **System** (follow the device's setting). Each
browser remembers its own choice.

![The home page in the dark theme](img/home-dark.png)

## Testing After Installation

To test that the system is installed properly:

1. Set up the single-QSO card in the [Card Designer](designer.md).
2. [Load a small log](loading.md).
3. Search for a callsign from that log on the home page and
   [print its card](retrieving.md).

If those three work, you have a successful installation.
