# Live check: jos

Forecasts as the page showed them, first issue of each UTC day, scored against station reports from 2026-11-05 to 2026-12-05T08:00Z: NiMet synops (0.1 C) where they exist, airport METARs (whole degrees) otherwise.

Skill is 1 - CRPS/reference; brackets are 95% intervals from resampling whole days. Raw models are scored as single values, so their CRPS is their absolute error.

17 days of forecasts, 104 reports.

## t2m (608 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| gnostiq | 608 | +1.64 | 1.70 | 1.27 |
| lapse | 608 | +0.31 | 1.15 | 1.15 |
| raw | 608 | +0.81 | 1.33 | 1.33 |
| raw:ecmwf_aifs025_single | 599 | +0.40 | 1.28 | 1.28 |
| raw:gem_global | 599 | +2.08 | 2.12 | 2.12 |
| raw:gfs_seamless | 608 | +0.33 | 1.10 | 1.10 |
| raw:icon_seamless | 608 | +0.67 | 1.09 | 1.09 |
| raw:jma_gsm | 599 | -0.10 | 1.40 | 1.40 |
| raw:meteofrance_arpege_world | 336 | +1.64 | 1.68 | 1.68 |

CRPSS vs raw: +0.043 [-0.161, +0.185]
CRPSS vs lapse: -0.106 [-0.391, +0.100]
CRPSS vs raw:ecmwf_aifs025_single: +0.015 [-0.256, +0.208]
CRPSS vs raw:gem_global: +0.407 [+0.354, +0.452]
CRPSS vs raw:gfs_seamless: -0.150 [-0.528, +0.067]
CRPSS vs raw:icon_seamless: -0.163 [-0.292, -0.060]
CRPSS vs raw:jma_gsm: +0.102 [-0.044, +0.211]
CRPSS vs raw:meteofrance_arpege_world: +0.282 [+0.156, +0.388]

## td2m (608 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| gnostiq | 608 | +0.99 | 1.69 | 1.24 |
| lapse | 608 | -5.82 | 5.85 | 5.85 |
| raw | 608 | -5.72 | 5.75 | 5.75 |
| raw:ecmwf_aifs025_single | 599 | -2.32 | 2.74 | 2.74 |
| raw:gem_global | 599 | -6.93 | 7.18 | 7.18 |
| raw:gfs_seamless | 608 | -6.55 | 6.65 | 6.65 |
| raw:icon_seamless | 608 | -3.31 | 3.70 | 3.70 |
| raw:jma_gsm | 599 | -6.14 | 6.38 | 6.38 |
| raw:meteofrance_arpege_world | 336 | -6.24 | 6.25 | 6.25 |

CRPSS vs raw: +0.785 [+0.719, +0.827]
CRPSS vs lapse: +0.789 [+0.730, +0.827]
CRPSS vs raw:ecmwf_aifs025_single: +0.552 [+0.343, +0.678]
CRPSS vs raw:gem_global: +0.829 [+0.787, +0.861]
CRPSS vs raw:gfs_seamless: +0.814 [+0.770, +0.845]
CRPSS vs raw:icon_seamless: +0.666 [+0.538, +0.744]
CRPSS vs raw:jma_gsm: +0.808 [+0.738, +0.851]
CRPSS vs raw:meteofrance_arpege_world: +0.818 [+0.771, +0.851]

## Track record: 12 days, day-ahead forecast as the page showed it

High from 11:00 to 17:00 and low from 04:00 to 08:00 local time, over the hours reported (at least 2 in each).

- High, gnostiq: average error 1.36 C, within 1 C on 22% of 9 days
- High, raw: average error 0.54 C, within 1 C on 100% of 9 days
- Low, gnostiq: average error 2.82 C, within 1 C on 0% of 5 days
- Low, raw: average error 4.08 C, within 1 C on 0% of 5 days
- Reports inside Gnostiq's 80% range: 37 of 81 hours (46%)

## Last 7 days, day-ahead forecast against reports

- t2m: report inside Gnostiq's 80% range 28 of 60 times (expect about 80%)
- td2m: report inside Gnostiq's 80% range 55 of 60 times (expect about 80%)

Highs and lows over the reported hours (Africa/Lagos days):

| day | hours | reported | Gnostiq | raw |
|---|---|---|---|---|
| 2026-11-28 | 9 | 30.5 / None | 32.3 / None | 31.5 / None |
| 2026-11-29 | 12 | 30.6 / 15.5 | 32.3 / 18.7 | 31.5 / 20.1 |
| 2026-11-30 | 9 | 30.8 / 16.2 | 31.9 / 17.9 | 31.0 / 19.3 |
| 2026-12-01 | 10 | 31.0 / 14.8 | 31.9 / 16.8 | 30.7 / 18.2 |
| 2026-12-02 | 4 | None / 13.5 | None / 16.7 | None / 17.8 |
| 2026-12-03 | 8 | 30.0 / None | 31.2 / None | 29.9 / None |
| 2026-12-04 | 8 | 30.0 / None | 31.6 / None | 30.6 / None |
