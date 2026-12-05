# Live check: abuja

Forecasts as the page showed them, first issue of each UTC day, scored against station reports from 2026-11-05 to 2026-12-05T08:00Z: NiMet synops (0.1 C) where they exist, airport METARs (whole degrees) otherwise.

Skill is 1 - CRPS/reference; brackets are 95% intervals from resampling whole days. Raw models are scored as single values, so their CRPS is their absolute error.

16 days of forecasts, 486 reports.

## t2m (1986 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| clim | 1986 | -2.36 | 2.44 | 1.72 |
| gnostiq | 1986 | -0.46 | 0.97 | 0.69 |
| lapse | 1986 | -0.67 | 1.37 | 1.37 |
| raw | 1986 | -0.57 | 1.34 | 1.34 |
| raw:ecmwf_aifs025_single | 1887 | +0.19 | 1.38 | 1.38 |
| raw:gem_global | 1887 | +0.46 | 1.24 | 1.24 |
| raw:gfs_seamless | 1986 | +0.80 | 1.45 | 1.45 |
| raw:icon_seamless | 1983 | -0.83 | 1.48 | 1.48 |
| raw:jma_gsm | 1887 | -0.07 | 2.45 | 2.45 |
| raw:meteofrance_arpege_world | 1157 | +1.30 | 1.92 | 1.92 |

CRPSS vs raw: +0.485 [+0.429, +0.534]
CRPSS vs lapse: +0.497 [+0.445, +0.544]
CRPSS vs clim: +0.599 [+0.558, +0.640]
CRPSS vs raw:ecmwf_aifs025_single: +0.497 [+0.439, +0.550]
CRPSS vs raw:gem_global: +0.440 [+0.329, +0.527]
CRPSS vs raw:gfs_seamless: +0.526 [+0.452, +0.594]
CRPSS vs raw:icon_seamless: +0.534 [+0.495, +0.579]
CRPSS vs raw:jma_gsm: +0.716 [+0.689, +0.740]
CRPSS vs raw:meteofrance_arpege_world: +0.655 [+0.578, +0.714]

## td2m (1986 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| clim | 1986 | -0.30 | 2.70 | 1.85 |
| gnostiq | 1986 | -0.01 | 2.28 | 1.61 |
| lapse | 1986 | -2.82 | 3.79 | 3.79 |
| raw | 1986 | -2.82 | 3.79 | 3.79 |
| raw:ecmwf_aifs025_single | 1887 | -2.80 | 3.59 | 3.59 |
| raw:gem_global | 1887 | -1.99 | 4.87 | 4.87 |
| raw:gfs_seamless | 1986 | -4.02 | 5.25 | 5.25 |
| raw:icon_seamless | 1983 | +2.30 | 3.15 | 3.15 |
| raw:jma_gsm | 1887 | -0.86 | 2.84 | 2.84 |
| raw:meteofrance_arpege_world | 1157 | -3.86 | 4.67 | 4.67 |

CRPSS vs raw: +0.574 [+0.515, +0.628]
CRPSS vs lapse: +0.574 [+0.513, +0.625]
CRPSS vs clim: +0.128 [+0.036, +0.213]
CRPSS vs raw:ecmwf_aifs025_single: +0.544 [+0.479, +0.616]
CRPSS vs raw:gem_global: +0.664 [+0.599, +0.722]
CRPSS vs raw:gfs_seamless: +0.692 [+0.626, +0.745]
CRPSS vs raw:icon_seamless: +0.487 [+0.294, +0.590]
CRPSS vs raw:jma_gsm: +0.425 [+0.272, +0.554]
CRPSS vs raw:meteofrance_arpege_world: +0.655 [+0.573, +0.719]

## Track record: 17 days, day-ahead forecast as the page showed it

High from 11:00 to 17:00 and low from 04:00 to 08:00 local time, over the hours reported (at least 2 in each).

- High, gnostiq: average error 0.81 C, within 1 C on 79% of 14 days
- High, raw: average error 1.58 C, within 1 C on 29% of 14 days
- Low, gnostiq: average error 0.76 C, within 1 C on 64% of 14 days
- Low, raw: average error 1.55 C, within 1 C on 21% of 14 days
- Reports inside Gnostiq's 80% range: 222 of 281 hours (79%)

## Last 7 days, day-ahead forecast against reports

- t2m: report inside Gnostiq's 80% range 112 of 154 times (expect about 80%)
- td2m: report inside Gnostiq's 80% range 117 of 154 times (expect about 80%)

Highs and lows over the reported hours (Africa/Lagos days):

| day | hours | reported | Gnostiq | raw |
|---|---|---|---|---|
| 2026-11-28 | 14 | 38.0 / None | 36.6 / None | 36.2 / None |
| 2026-11-29 | 24 | 37.5 / 22.0 | 36.6 / 22.4 | 35.5 / 23.5 |
| 2026-11-30 | 22 | 37.8 / 20.4 | 36.1 / 21.7 | 35.2 / 23.0 |
| 2026-12-01 | 19 | 37.7 / 22.8 | 35.9 / 21.7 | 35.0 / 23.9 |
| 2026-12-02 | 24 | 36.7 / 21.8 | 36.0 / 21.3 | 34.9 / 23.4 |
| 2026-12-03 | 24 | 35.2 / 20.1 | 35.5 / 21.6 | 34.4 / 24.0 |
| 2026-12-04 | 21 | 35.1 / 22.3 | 36.1 / 21.6 | 34.6 / 23.9 |
| 2026-12-05 | 6 | None / 22.3 | None / 22.3 | None / 24.0 |
