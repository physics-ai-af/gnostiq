# Live check: jos

Forecasts as the page showed them, first issue of each UTC day, scored against station reports from 2026-11-12 to 2026-12-12T02:00Z: NiMet synops (0.1 C) where they exist, airport METARs (whole degrees) otherwise.

Skill is 1 - CRPS/reference; brackets are 95% intervals from resampling whole days. Raw models are scored as single values, so their CRPS is their absolute error.

24 days of forecasts, 0 reports.

## t2m (0 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|


## td2m (0 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|


## Track record: 18 days, day-ahead forecast as the page showed it

High from 11:00 to 17:00 and low from 04:00 to 08:00 local time, over the hours reported (at least 2 in each).

- High, gnostiq: average error 1.59 C, within 1 C on 23% of 13 days
- High, raw: average error 0.95 C, within 1 C on 77% of 13 days
- Low, gnostiq: average error 2.29 C, within 1 C on 14% of 7 days
- Low, raw: average error 3.44 C, within 1 C on 0% of 7 days
- Reports inside Gnostiq's 80% range: 49 of 110 hours (45%)
