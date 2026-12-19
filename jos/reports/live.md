# Live check: jos

Forecasts as the page showed them, first issue of each UTC day, scored against station reports from 2026-11-19 to 2026-12-19T17:00Z: NiMet synops (0.1 C) where they exist, airport METARs (whole degrees) otherwise.

Skill is 1 - CRPS/reference; brackets are 95% intervals from resampling whole days. Raw models are scored as single values, so their CRPS is their absolute error.

32 days of forecasts, 139 reports.

## t2m (984 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| gnostiq | 984 | +1.88 | 1.98 | 1.52 |
| lapse | 984 | +0.73 | 1.49 | 1.49 |
| raw | 984 | +1.23 | 1.73 | 1.73 |
| raw:ecmwf_aifs025_single | 975 | +0.54 | 1.47 | 1.47 |
| raw:gem_global | 975 | +2.15 | 2.24 | 2.24 |
| raw:gfs_seamless | 984 | +0.56 | 1.30 | 1.30 |
| raw:icon_seamless | 984 | +0.75 | 1.22 | 1.22 |
| raw:jma_gsm | 975 | +0.23 | 1.56 | 1.56 |
| raw:meteofrance_arpege_world | 555 | +1.91 | 2.07 | 2.07 |

CRPSS vs raw: +0.122 [+0.002, +0.224]
CRPSS vs lapse: -0.023 [-0.168, +0.113]
CRPSS vs raw:ecmwf_aifs025_single: -0.034 [-0.231, +0.158]
CRPSS vs raw:gem_global: +0.324 [+0.245, +0.393]
CRPSS vs raw:gfs_seamless: -0.167 [-0.393, +0.010]
CRPSS vs raw:icon_seamless: -0.249 [-0.379, -0.129]
CRPSS vs raw:jma_gsm: +0.030 [-0.103, +0.167]
CRPSS vs raw:meteofrance_arpege_world: +0.297 [+0.221, +0.371]

## td2m (984 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| gnostiq | 984 | +1.07 | 1.72 | 1.25 |
| lapse | 984 | -5.82 | 5.84 | 5.84 |
| raw | 984 | -5.72 | 5.74 | 5.74 |
| raw:ecmwf_aifs025_single | 975 | -2.57 | 2.86 | 2.86 |
| raw:gem_global | 975 | -6.39 | 6.54 | 6.54 |
| raw:gfs_seamless | 984 | -5.89 | 5.96 | 5.96 |
| raw:icon_seamless | 984 | -3.32 | 3.59 | 3.59 |
| raw:jma_gsm | 975 | -6.32 | 6.47 | 6.47 |
| raw:meteofrance_arpege_world | 555 | -5.30 | 5.31 | 5.31 |

CRPSS vs raw: +0.783 [+0.748, +0.816]
CRPSS vs lapse: +0.786 [+0.744, +0.817]
CRPSS vs raw:ecmwf_aifs025_single: +0.565 [+0.437, +0.650]
CRPSS vs raw:gem_global: +0.810 [+0.774, +0.840]
CRPSS vs raw:gfs_seamless: +0.791 [+0.751, +0.820]
CRPSS vs raw:icon_seamless: +0.653 [+0.576, +0.716]
CRPSS vs raw:jma_gsm: +0.808 [+0.764, +0.842]
CRPSS vs raw:meteofrance_arpege_world: +0.780 [+0.727, +0.819]

## Track record: 20 days, day-ahead forecast as the page showed it

High from 11:00 to 17:00 and low from 04:00 to 08:00 local time, over the hours reported (at least 2 in each).

- High, gnostiq: average error 1.48 C, within 1 C on 25% of 16 days
- High, raw: average error 0.93 C, within 1 C on 81% of 16 days
- Low, gnostiq: average error 2.29 C, within 1 C on 14% of 7 days
- Low, raw: average error 3.44 C, within 1 C on 0% of 7 days
- Reports inside Gnostiq's 80% range: 59 of 132 hours (45%)

## Last 7 days, day-ahead forecast against reports

- t2m: report inside Gnostiq's 80% range 5 of 15 times (expect about 80%)
- td2m: report inside Gnostiq's 80% range 12 of 15 times (expect about 80%)

Highs and lows over the reported hours (Africa/Lagos days):

| day | hours | reported | Gnostiq | raw |
|---|---|---|---|---|
| 2026-12-18 | 5 | 28.6 / None | 29.9 / None | 29.4 / None |
| 2026-12-19 | 10 | 28.0 / None | 29.6 / None | 29.0 / None |
