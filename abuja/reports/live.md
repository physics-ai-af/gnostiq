# Live check: abuja

Forecasts as the page showed them, first issue of each UTC day, scored against station reports from 2026-11-06 to 2026-12-06T07:00Z: NiMet synops (0.1 C) where they exist, airport METARs (whole degrees) otherwise.

Skill is 1 - CRPS/reference; brackets are 95% intervals from resampling whole days. Raw models are scored as single values, so their CRPS is their absolute error.

18 days of forecasts, 495 reports.

## t2m (2154 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| clim | 2154 | -2.21 | 2.35 | 1.65 |
| gnostiq | 2154 | -0.31 | 1.01 | 0.71 |
| lapse | 2154 | -0.45 | 1.43 | 1.43 |
| raw | 2154 | -0.35 | 1.40 | 1.40 |
| raw:ecmwf_aifs025_single | 2055 | +0.30 | 1.41 | 1.41 |
| raw:gem_global | 2055 | +0.61 | 1.33 | 1.33 |
| raw:gfs_seamless | 2154 | +0.96 | 1.57 | 1.57 |
| raw:icon_seamless | 2151 | -0.64 | 1.50 | 1.50 |
| raw:jma_gsm | 2055 | +0.13 | 2.47 | 2.47 |
| raw:meteofrance_arpege_world | 1248 | +1.54 | 2.11 | 2.11 |

CRPSS vs raw: +0.493 [+0.438, +0.545]
CRPSS vs lapse: +0.502 [+0.446, +0.553]
CRPSS vs clim: +0.569 [+0.496, +0.627]
CRPSS vs raw:ecmwf_aifs025_single: +0.491 [+0.436, +0.544]
CRPSS vs raw:gem_global: +0.461 [+0.363, +0.540]
CRPSS vs raw:gfs_seamless: +0.546 [+0.473, +0.618]
CRPSS vs raw:icon_seamless: +0.524 [+0.487, +0.565]
CRPSS vs raw:jma_gsm: +0.709 [+0.684, +0.732]
CRPSS vs raw:meteofrance_arpege_world: +0.676 [+0.602, +0.736]

## td2m (2154 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| clim | 2154 | -0.05 | 2.71 | 1.85 |
| gnostiq | 2154 | +0.16 | 2.28 | 1.61 |
| lapse | 2154 | -2.87 | 3.84 | 3.84 |
| raw | 2154 | -2.87 | 3.84 | 3.84 |
| raw:ecmwf_aifs025_single | 2055 | -2.75 | 3.54 | 3.54 |
| raw:gem_global | 2055 | -1.83 | 4.81 | 4.81 |
| raw:gfs_seamless | 2154 | -3.87 | 5.19 | 5.19 |
| raw:icon_seamless | 2151 | +2.54 | 3.34 | 3.34 |
| raw:jma_gsm | 2055 | -1.18 | 3.03 | 3.03 |
| raw:meteofrance_arpege_world | 1248 | -3.74 | 4.68 | 4.68 |

CRPSS vs raw: +0.581 [+0.518, +0.643]
CRPSS vs lapse: +0.581 [+0.514, +0.644]
CRPSS vs clim: +0.130 [+0.053, +0.215]
CRPSS vs raw:ecmwf_aifs025_single: +0.539 [+0.471, +0.613]
CRPSS vs raw:gem_global: +0.661 [+0.600, +0.724]
CRPSS vs raw:gfs_seamless: +0.690 [+0.629, +0.747]
CRPSS vs raw:icon_seamless: +0.518 [+0.325, +0.612]
CRPSS vs raw:jma_gsm: +0.462 [+0.291, +0.574]
CRPSS vs raw:meteofrance_arpege_world: +0.659 [+0.582, +0.718]

## Track record: 18 days, day-ahead forecast as the page showed it

High from 11:00 to 17:00 and low from 04:00 to 08:00 local time, over the hours reported (at least 2 in each).

- High, gnostiq: average error 0.92 C, within 1 C on 73% of 15 days
- High, raw: average error 1.49 C, within 1 C on 33% of 15 days
- Low, gnostiq: average error 0.85 C, within 1 C on 60% of 15 days
- Low, raw: average error 1.77 C, within 1 C on 20% of 15 days
- Reports inside Gnostiq's 80% range: 234 of 303 hours (77%)

## Last 7 days, day-ahead forecast against reports

- t2m: report inside Gnostiq's 80% range 106 of 153 times (expect about 80%)
- td2m: report inside Gnostiq's 80% range 115 of 153 times (expect about 80%)

Highs and lows over the reported hours (Africa/Lagos days):

| day | hours | reported | Gnostiq | raw |
|---|---|---|---|---|
| 2026-11-29 | 15 | 37.5 / None | 36.6 / None | 35.5 / None |
| 2026-11-30 | 22 | 37.8 / 20.4 | 36.1 / 21.7 | 35.2 / 23.0 |
| 2026-12-01 | 19 | 37.7 / 22.8 | 35.9 / 21.7 | 35.0 / 23.9 |
| 2026-12-02 | 24 | 36.7 / 21.8 | 36.0 / 21.3 | 34.9 / 23.4 |
| 2026-12-03 | 24 | 35.2 / 20.1 | 35.5 / 21.6 | 34.4 / 24.0 |
| 2026-12-04 | 21 | 35.1 / 22.3 | 36.1 / 21.6 | 34.6 / 23.9 |
| 2026-12-05 | 19 | 34.5 / 22.3 | 36.9 / 22.3 | 34.8 / 24.0 |
| 2026-12-06 | 9 | None / 19.0 | None / 21.1 | None / 23.8 |
