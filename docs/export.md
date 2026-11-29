# ADIF Export

**ADIF Export** in the menu downloads every QSO in Firefly QSL as one ADIF
file. You need to be logged in. Use it to back up what has been loaded,
or to load the QSOs into another logging program.

The file is named after the club callsign and today's UTC date, for
example `Q1ABC-20261128.adi`. It is ADIF 3.1.8 and includes every station
callsign loaded.

## Fields

| ADIF field | Contains |
|------------|----------|
| `CALL` | Worked callsign |
| `QSO_DATE` | Date |
| `TIME_ON` | Time, `HHMM` |
| `BAND` | Band |
| `FREQ` | Frequency in MHz |
| `MODE` | Mode |
| `RST_RCVD` | RST received |
| `OPERATOR` | Operator |
| `STATION_CALLSIGN` | The callsign the log was loaded under |
| `MY_CITY` | The QTH / location entered when the log was loaded |
| `COMMENT` | Comment |

Empty values are left out. A QSO with no frequency in the original log has
no `FREQ` in the export.

An exported record looks like this (on one line in the file):

```text
<CALL:4>Q1DX <BAND:3>20M <FREQ:6>14.074 <MODE:3>FT8 <RST_RCVD:3>-08
<MY_CITY:17>Medina County, OH <OPERATOR:5>Q1ABC <STATION_CALLSIGN:5>Q1ABC
<QSO_DATE:8>20261003 <TIME_ON:4>1421 <COMMENT:22>Club anniversary event <EOR>
```

!!! note
    Firefly QSL stores times to the minute, so seconds from the original
    log are not in the export.
