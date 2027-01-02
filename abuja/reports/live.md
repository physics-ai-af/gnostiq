# Live check: abuja

Forecasts as the page showed them, first issue of each UTC day, scored against station reports from 2026-12-03 to 2027-01-02T16:00Z: NiMet synops (0.1 C) where they exist, airport METARs (whole degrees) otherwise.

Skill is 1 - CRPS/reference; brackets are 95% intervals from resampling whole days. Raw models are scored as single values, so their CRPS is their absolute error.

37 days of forecasts, 604 reports.

## t2m (4223 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| clim | 4223 | -1.00 | 1.42 | 0.97 |
| gnostiq | 4223 | +0.02 | 0.94 | 0.68 |
| lapse | 4223 | +0.59 | 1.33 | 1.33 |
| raw | 4223 | +0.69 | 1.36 | 1.36 |
| raw:ecmwf_aifs025_single | 4223 | +0.48 | 1.46 | 1.46 |
| raw:gem_global | 4223 | -0.01 | 1.34 | 1.34 |
| raw:gfs_seamless | 4223 | +2.01 | 2.22 | 2.22 |
| raw:icon_seamless | 4182 | -0.81 | 2.19 | 2.19 |
| raw:jma_gsm | 4223 | +0.78 | 2.08 | 2.08 |
| raw:meteofrance_arpege_world | 2386 | +3.25 | 3.30 | 3.30 |

CRPSS vs raw: +0.502 [+0.439, +0.560]
CRPSS vs lapse: +0.492 [+0.436, +0.546]
CRPSS vs clim: +0.306 [+0.205, +0.388]
CRPSS vs raw:ecmwf_aifs025_single: +0.536 [+0.474, +0.593]
CRPSS vs raw:gem_global: +0.497 [+0.456, +0.537]
CRPSS vs raw:gfs_seamless: +0.695 [+0.654, +0.734]
CRPSS vs raw:icon_seamless: +0.691 [+0.649, +0.725]
CRPSS vs raw:jma_gsm: +0.676 [+0.632, +0.709]
CRPSS vs raw:meteofrance_arpege_world: +0.796 [+0.773, +0.818]

## td2m (4223 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| clim | 4223 | +1.79 | 2.99 | 2.07 |
| gnostiq | 4223 | +1.47 | 2.35 | 1.66 |
| lapse | 4223 | -4.02 | 4.40 | 4.40 |
| raw | 4223 | -4.02 | 4.40 | 4.40 |
| raw:ecmwf_aifs025_single | 4223 | -2.22 | 2.85 | 2.85 |
| raw:gem_global | 4223 | -2.64 | 4.11 | 4.11 |
| raw:gfs_seamless | 4223 | -3.61 | 5.26 | 5.26 |
| raw:icon_seamless | 4182 | -0.17 | 3.02 | 3.02 |
| raw:jma_gsm | 4223 | -4.58 | 5.50 | 5.50 |
| raw:meteofrance_arpege_world | 2386 | -5.01 | 5.78 | 5.78 |

CRPSS vs raw: +0.624 [+0.566, +0.688]
CRPSS vs lapse: +0.624 [+0.561, +0.679]
CRPSS vs clim: +0.199 [+0.056, +0.309]
CRPSS vs raw:ecmwf_aifs025_single: +0.418 [+0.283, +0.524]
CRPSS vs raw:gem_global: +0.596 [+0.528, +0.659]
CRPSS vs raw:gfs_seamless: +0.685 [+0.617, +0.738]
CRPSS vs raw:icon_seamless: +0.452 [+0.340, +0.545]
CRPSS vs raw:jma_gsm: +0.698 [+0.645, +0.746]
CRPSS vs raw:meteofrance_arpege_world: +0.722 [+0.672, +0.766]

## Track record: 45 days, day-ahead forecast as the page showed it

High from 11:00 to 17:00 and low from 04:00 to 08:00 local time, over the hours reported (at least 2 in each).

- High, gnostiq: average error 0.69 C, within 1 C on 80% of 40 days
- High, raw: average error 0.93 C, within 1 C on 57% of 40 days
- Low, gnostiq: average error 0.77 C, within 1 C on 72% of 36 days
- Low, raw: average error 1.83 C, within 1 C on 22% of 36 days
- Reports inside Gnostiq's 80% range: 613 of 809 hours (76%)

## Last 7 days, day-ahead forecast against reports

- t2m: report inside Gnostiq's 80% range 131 of 155 times (expect about 80%)
- td2m: report inside Gnostiq's 80% range 101 of 155 times (expect about 80%)

Highs and lows over the reported hours (Africa/Lagos days):

| day | hours | reported | Gnostiq | raw |
|---|---|---|---|---|
| 2026-12-27 | 19 | 36.2 / None | 36.3 / None | 36.1 / None |
| 2026-12-28 | 24 | 35.0 / 20.8 | 35.3 / 20.0 | 34.5 / 22.0 |
| 2026-12-29 | 18 | 37.0 / None | 36.2 / None | 36.9 / None |
| 2026-12-30 | 24 | 37.9 / 21.5 | 36.7 / 21.5 | 36.7 / 24.1 |
| 2026-12-31 | 24 | 37.4 / 19.7 | 36.3 / 20.5 | 35.4 / 22.6 |
| 2027-01-01 | 23 | 36.2 / 19.7 | 36.6 / 20.7 | 35.7 / 22.2 |
| 2027-01-02 | 17 | 36.8 / 21.2 | 36.1 / 20.6 | 36.5 / 22.8 |
