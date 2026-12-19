# Live check: abuja

Forecasts as the page showed them, first issue of each UTC day, scored against station reports from 2026-11-19 to 2026-12-19T17:00Z: NiMet synops (0.1 C) where they exist, airport METARs (whole degrees) otherwise.

Skill is 1 - CRPS/reference; brackets are 95% intervals from resampling whole days. Raw models are scored as single values, so their CRPS is their absolute error.

31 days of forecasts, 546 reports.

## t2m (3602 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| clim | 3602 | -1.73 | 1.95 | 1.36 |
| gnostiq | 3602 | -0.23 | 1.01 | 0.72 |
| lapse | 3602 | -0.17 | 1.34 | 1.34 |
| raw | 3602 | -0.07 | 1.33 | 1.33 |
| raw:ecmwf_aifs025_single | 3508 | +0.16 | 1.33 | 1.33 |
| raw:gem_global | 3508 | +0.39 | 1.36 | 1.36 |
| raw:gfs_seamless | 3602 | +1.22 | 1.67 | 1.67 |
| raw:icon_seamless | 3583 | -0.75 | 1.89 | 1.89 |
| raw:jma_gsm | 3508 | +0.40 | 2.23 | 2.23 |
| raw:meteofrance_arpege_world | 2079 | +2.17 | 2.52 | 2.52 |

CRPSS vs raw: +0.459 [+0.402, +0.512]
CRPSS vs lapse: +0.462 [+0.402, +0.512]
CRPSS vs clim: +0.472 [+0.369, +0.547]
CRPSS vs raw:ecmwf_aifs025_single: +0.455 [+0.378, +0.516]
CRPSS vs raw:gem_global: +0.465 [+0.407, +0.518]
CRPSS vs raw:gfs_seamless: +0.568 [+0.522, +0.610]
CRPSS vs raw:icon_seamless: +0.620 [+0.567, +0.670]
CRPSS vs raw:jma_gsm: +0.675 [+0.620, +0.711]
CRPSS vs raw:meteofrance_arpege_world: +0.720 [+0.675, +0.759]

## td2m (3602 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| clim | 3602 | +1.44 | 3.22 | 2.25 |
| gnostiq | 3602 | +0.72 | 2.29 | 1.62 |
| lapse | 3602 | -3.51 | 4.13 | 4.13 |
| raw | 3602 | -3.51 | 4.13 | 4.13 |
| raw:ecmwf_aifs025_single | 3508 | -2.73 | 3.28 | 3.28 |
| raw:gem_global | 3508 | -2.53 | 4.55 | 4.55 |
| raw:gfs_seamless | 3602 | -4.02 | 5.10 | 5.10 |
| raw:icon_seamless | 3583 | +0.99 | 3.13 | 3.13 |
| raw:jma_gsm | 3508 | -3.18 | 4.58 | 4.58 |
| raw:meteofrance_arpege_world | 2079 | -4.20 | 5.00 | 5.00 |

CRPSS vs raw: +0.607 [+0.535, +0.674]
CRPSS vs lapse: +0.607 [+0.538, +0.671]
CRPSS vs clim: +0.277 [+0.178, +0.357]
CRPSS vs raw:ecmwf_aifs025_single: +0.502 [+0.396, +0.595]
CRPSS vs raw:gem_global: +0.641 [+0.576, +0.701]
CRPSS vs raw:gfs_seamless: +0.682 [+0.624, +0.733]
CRPSS vs raw:icon_seamless: +0.483 [+0.343, +0.585]
CRPSS vs raw:jma_gsm: +0.643 [+0.543, +0.723]
CRPSS vs raw:meteofrance_arpege_world: +0.684 [+0.622, +0.737]

## Track record: 31 days, day-ahead forecast as the page showed it

High from 11:00 to 17:00 and low from 04:00 to 08:00 local time, over the hours reported (at least 2 in each).

- High, gnostiq: average error 0.73 C, within 1 C on 81% of 26 days
- High, raw: average error 1.11 C, within 1 C on 50% of 26 days
- Low, gnostiq: average error 0.82 C, within 1 C on 62% of 24 days
- Low, raw: average error 1.63 C, within 1 C on 29% of 24 days
- Reports inside Gnostiq's 80% range: 362 of 495 hours (73%)

## Last 7 days, day-ahead forecast against reports

- t2m: report inside Gnostiq's 80% range 53 of 65 times (expect about 80%)
- td2m: report inside Gnostiq's 80% range 47 of 65 times (expect about 80%)

Highs and lows over the reported hours (Africa/Lagos days):

| day | hours | reported | Gnostiq | raw |
|---|---|---|---|---|
| 2026-12-13 | 11 | 36.0 / None | 36.5 / None | 36.4 / None |
| 2026-12-14 | 5 | 34.0 / None | 33.8 / None | 33.6 / None |
| 2026-12-16 | 9 | 35.0 / 20.0 | 34.6 / 19.0 | 33.4 / 20.9 |
| 2026-12-17 | 5 | None / 19.0 | None / 19.1 | None / 21.7 |
| 2026-12-18 | 10 | 35.4 / None | 35.9 / None | 35.6 / None |
| 2026-12-19 | 17 | 35.5 / 19.5 | 36.0 / 18.7 | 35.4 / 21.0 |
