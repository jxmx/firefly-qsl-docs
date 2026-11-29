# Firefly QSL

Firefly QSL is a simple QSL manager for amateur radio clubs and
individuals who don't need the complex QSL management systems used by
major contesters and DXpeditions. The station uploads its ADIF logs, and
anyone it worked can look up their callsign and download a QSL card
with their contact printed on it.

The primary design goal is that hams of all computer skill levels can use
it. Loading a log is three screens: choose the file, review the QSOs,
commit. Getting a QSL is just as short: enter a callsign, tick the
contacts, download the card.

Firefly QSL was originally written for the Silvercreek Amateur Radio
Association's 40th Anniversary Special Event. It was previously named
Smooth QSL and was renamed to match the
[Firefly Field Day Logger](https://packetwarriors.com/firefly-logger).

![A QSL card drawn by Firefly QSL with two QSOs on it](img/card-multi.jpg)

## Features
- Web-based: nothing for the station or the people it worked to install
- Loads ADIF 2 and ADIF 3 (non-XML) logs from any logging program
- Review step before any QSO is saved
- Several station callsigns on one install: club call, 1×1 special event
  calls, or individual members' calls
- Web-based [Card Designer](designer.md): upload your card artwork and drag
  the callsign and QSO fields into place
- Optional multi-QSO card that prints several contacts on one certificate
- Cards are drawn on demand and never stored on the server
- [ADIF export](export.md) of everything loaded
- [Embeddable](embedding.md) in a club website or QRZ.com page
- Light and dark themes
- Built to face the public internet: hashed passwords, login and rendering
  rate limits, and CSRF protection
  (see [Security Notes](security.md))

## Where to start

- **Setting up a new install?** Read the [Security Notes](security.md), then
  follow [Installation](installation.md).
- **Upgrading from Smooth QSL / Firefly QSL 2.x?** Follow
  [Upgrading from 2.x](upgrading.md).
- **Loading logs for your station?** See [Loading Logs](loading.md).
- **Adding it to your club website?** See
  [Embedding in Another Site](embedding.md).
- **Looking for your QSL card?** See [Getting Your QSL](retrieving.md).

[GitHub](https://github.com/jxmx/firefly-qsl)
