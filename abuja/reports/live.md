# Live check: abuja

Forecasts as the page showed them, first issue of each UTC day, scored against station reports from 2026-11-26 to 2026-12-26T10:00Z: NiMet synops (0.1 C) where they exist, airport METARs (whole degrees) otherwise.

Skill is 1 - CRPS/reference; brackets are 95% intervals from resampling whole days. Raw models are scored as single values, so their CRPS is their absolute error.

37 days of forecasts, 603 reports.

## t2m (4262 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| clim | 4262 | -1.42 | 1.77 | 1.23 |
| gnostiq | 4262 | -0.12 | 1.02 | 0.73 |
| lapse | 4262 | +0.10 | 1.40 | 1.40 |
| raw | 4262 | +0.20 | 1.40 | 1.40 |
| raw:ecmwf_aifs025_single | 4262 | +0.40 | 1.43 | 1.43 |
| raw:gem_global | 4262 | +0.14 | 1.38 | 1.38 |
| raw:gfs_seamless | 4262 | +1.51 | 1.88 | 1.88 |
| raw:icon_seamless | 4229 | -0.75 | 2.09 | 2.09 |
| raw:jma_gsm | 4262 | +0.54 | 2.22 | 2.22 |
| raw:meteofrance_arpege_world | 2413 | +2.61 | 2.82 | 2.82 |

CRPSS vs raw: +0.479 [+0.431, +0.525]
CRPSS vs lapse: +0.477 [+0.421, +0.522]
CRPSS vs clim: +0.407 [+0.291, +0.495]
CRPSS vs raw:ecmwf_aifs025_single: +0.491 [+0.427, +0.545]
CRPSS vs raw:gem_global: +0.469 [+0.409, +0.516]
CRPSS vs raw:gfs_seamless: +0.611 [+0.561, +0.653]
CRPSS vs raw:icon_seamless: +0.650 [+0.594, +0.693]
CRPSS vs raw:jma_gsm: +0.670 [+0.631, +0.703]
CRPSS vs raw:meteofrance_arpege_world: +0.747 [+0.717, +0.773]

## td2m (4262 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| clim | 4262 | +1.47 | 3.07 | 2.14 |
| gnostiq | 4262 | +0.95 | 2.23 | 1.58 |
| lapse | 4262 | -3.45 | 4.11 | 4.11 |
| raw | 4262 | -3.45 | 4.11 | 4.11 |
| raw:ecmwf_aifs025_single | 4262 | -2.19 | 2.93 | 2.93 |
| raw:gem_global | 4262 | -2.43 | 4.20 | 4.20 |
| raw:gfs_seamless | 4262 | -4.37 | 5.38 | 5.38 |
| raw:icon_seamless | 4229 | +0.43 | 3.17 | 3.17 |
| raw:jma_gsm | 4262 | -3.03 | 4.57 | 4.57 |
| raw:meteofrance_arpege_world | 2413 | -4.74 | 5.52 | 5.52 |

CRPSS vs raw: +0.615 [+0.548, +0.675]
CRPSS vs lapse: +0.615 [+0.550, +0.680]
CRPSS vs clim: +0.263 [+0.174, +0.334]
CRPSS vs raw:ecmwf_aifs025_single: +0.460 [+0.358, +0.548]
CRPSS vs raw:gem_global: +0.623 [+0.566, +0.680]
CRPSS vs raw:gfs_seamless: +0.706 [+0.653, +0.755]
CRPSS vs raw:icon_seamless: +0.502 [+0.392, +0.580]
CRPSS vs raw:jma_gsm: +0.654 [+0.568, +0.722]
CRPSS vs raw:meteofrance_arpege_world: +0.716 [+0.659, +0.764]

## Track record: 38 days, day-ahead forecast as the page showed it

High from 11:00 to 17:00 and low from 04:00 to 08:00 local time, over the hours reported (at least 2 in each).

- High, gnostiq: average error 0.70 C, within 1 C on 81% of 32 days
- High, raw: average error 1.02 C, within 1 C on 53% of 32 days
- Low, gnostiq: average error 0.79 C, within 1 C on 68% of 31 days
- Low, raw: average error 1.78 C, within 1 C on 26% of 31 days
- Reports inside Gnostiq's 80% range: 478 of 648 hours (74%)

## Last 7 days, day-ahead forecast against reports

- t2m: report inside Gnostiq's 80% range 118 of 160 times (expect about 80%)
- td2m: report inside Gnostiq's 80% range 124 of 160 times (expect about 80%)

Highs and lows over the reported hours (Africa/Lagos days):

| day | hours | reported | Gnostiq | raw |
|---|---|---|---|---|
| 2026-12-19 | 12 | 35.5 / None | 36.0 / None | 35.4 / None |
| 2026-12-20 | 19 | 36.3 / 18.8 | 36.1 / 18.7 | 35.1 / 20.1 |
| 2026-12-21 | 24 | 35.8 / 20.0 | 35.9 / 19.5 | 34.6 / 20.7 |
| 2026-12-22 | 22 | 37.0 / 19.2 | 36.3 / 19.7 | 36.4 / 21.8 |
| 2026-12-23 | 24 | 36.5 / 20.5 | 36.5 / 19.6 | 36.6 / 21.8 |
| 2026-12-24 | 24 | 35.5 / 19.8 | 36.1 / 19.7 | 35.0 / 22.6 |
| 2026-12-25 | 23 | 34.1 / 21.7 | 35.7 / 21.4 | 34.3 / 23.5 |
| 2026-12-26 | 12 | None / 19.2 | None / 21.7 | None / 24.7 |
