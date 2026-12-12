# Live check: abuja

Forecasts as the page showed them, first issue of each UTC day, scored against station reports from 2026-11-12 to 2026-12-12T02:00Z: NiMet synops (0.1 C) where they exist, airport METARs (whole degrees) otherwise.

Skill is 1 - CRPS/reference; brackets are 95% intervals from resampling whole days. Raw models are scored as single values, so their CRPS is their absolute error.

23 days of forecasts, 286 reports.

## t2m (1505 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| clim | 1505 | -1.85 | 2.45 | 1.80 |
| gnostiq | 1505 | -0.21 | 1.31 | 0.99 |
| lapse | 1505 | -0.14 | 1.64 | 1.64 |
| raw | 1505 | -0.04 | 1.63 | 1.63 |
| raw:ecmwf_aifs025_single | 1450 | +0.23 | 1.68 | 1.68 |
| raw:gem_global | 1450 | +0.62 | 1.50 | 1.50 |
| raw:gfs_seamless | 1505 | +1.08 | 1.75 | 1.75 |
| raw:icon_seamless | 1497 | -0.69 | 2.05 | 2.05 |
| raw:jma_gsm | 1450 | +0.53 | 2.63 | 2.63 |
| raw:meteofrance_arpege_world | 863 | +2.19 | 2.73 | 2.73 |

CRPSS vs raw: +0.395 [+0.321, +0.471]
CRPSS vs lapse: +0.400 [+0.325, +0.479]
CRPSS vs clim: +0.452 [+0.357, +0.549]
CRPSS vs raw:ecmwf_aifs025_single: +0.403 [+0.339, +0.475]
CRPSS vs raw:gem_global: +0.333 [+0.235, +0.437]
CRPSS vs raw:gfs_seamless: +0.436 [+0.354, +0.532]
CRPSS vs raw:icon_seamless: +0.519 [+0.437, +0.602]
CRPSS vs raw:jma_gsm: +0.619 [+0.557, +0.678]
CRPSS vs raw:meteofrance_arpege_world: +0.654 [+0.570, +0.731]

## td2m (1490 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| clim | 1490 | +1.80 | 3.44 | 2.48 |
| gnostiq | 1490 | +1.12 | 2.62 | 1.90 |
| lapse | 1490 | -2.57 | 3.70 | 3.70 |
| raw | 1490 | -2.57 | 3.70 | 3.70 |
| raw:ecmwf_aifs025_single | 1435 | -2.10 | 3.10 | 3.10 |
| raw:gem_global | 1435 | -1.66 | 4.55 | 4.55 |
| raw:gfs_seamless | 1490 | -3.24 | 4.84 | 4.84 |
| raw:icon_seamless | 1482 | +2.02 | 3.36 | 3.36 |
| raw:jma_gsm | 1435 | -1.75 | 4.00 | 4.00 |
| raw:meteofrance_arpege_world | 855 | -3.51 | 4.75 | 4.75 |

CRPSS vs raw: +0.488 [+0.387, +0.585]
CRPSS vs lapse: +0.488 [+0.381, +0.581]
CRPSS vs clim: +0.234 [+0.097, +0.348]
CRPSS vs raw:ecmwf_aifs025_single: +0.378 [+0.168, +0.517]
CRPSS vs raw:gem_global: +0.576 [+0.489, +0.666]
CRPSS vs raw:gfs_seamless: +0.607 [+0.530, +0.685]
CRPSS vs raw:icon_seamless: +0.439 [+0.255, +0.549]
CRPSS vs raw:jma_gsm: +0.518 [+0.393, +0.618]
CRPSS vs raw:meteofrance_arpege_world: +0.615 [+0.518, +0.686]

## Track record: 24 days, day-ahead forecast as the page showed it

High from 11:00 to 17:00 and low from 04:00 to 08:00 local time, over the hours reported (at least 2 in each).

- High, gnostiq: average error 0.83 C, within 1 C on 75% of 20 days
- High, raw: average error 1.30 C, within 1 C on 40% of 20 days
- Low, gnostiq: average error 0.83 C, within 1 C on 60% of 20 days
- Low, raw: average error 1.67 C, within 1 C on 25% of 20 days
- Reports inside Gnostiq's 80% range: 297 of 409 hours (73%)

## Last 7 days, day-ahead forecast against reports

- t2m: report inside Gnostiq's 80% range 42 of 67 times (expect about 80%)
- td2m: report inside Gnostiq's 80% range 37 of 66 times (expect about 80%)

Highs and lows over the reported hours (Africa/Lagos days):

| day | hours | reported | Gnostiq | raw |
|---|---|---|---|---|
| 2026-12-05 | 10 | 33.0 / None | 34.9 / None | 34.1 / None |
| 2026-12-07 | 16 | 36.0 / 23.0 | 35.7 / 20.4 | 34.5 / 23.3 |
| 2026-12-08 | 9 | None / 22.0 | None / 20.4 | None / 23.2 |
| 2026-12-09 | 12 | 35.0 / 20.0 | 36.1 / 19.9 | 35.3 / 22.3 |
| 2026-12-10 | 3 | None / 21.0 | None / 19.8 | None / 21.5 |
| 2026-12-11 | 7 | 35.0 / None | 35.8 / None | 35.0 / None |
