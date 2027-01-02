# Live check: jos

Forecasts as the page showed them, first issue of each UTC day, scored against station reports from 2026-12-03 to 2027-01-02T16:00Z: NiMet synops (0.1 C) where they exist, airport METARs (whole degrees) otherwise.

Skill is 1 - CRPS/reference; brackets are 95% intervals from resampling whole days. Raw models are scored as single values, so their CRPS is their absolute error.

37 days of forecasts, 157 reports.

## t2m (1099 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| gnostiq | 1099 | +1.54 | 1.73 | 1.29 |
| lapse | 1099 | +0.77 | 1.55 | 1.55 |
| raw | 1099 | +1.27 | 1.77 | 1.77 |
| raw:ecmwf_aifs025_single | 1099 | +0.51 | 1.51 | 1.51 |
| raw:gem_global | 1099 | +1.57 | 1.81 | 1.81 |
| raw:gfs_seamless | 1099 | +0.54 | 1.40 | 1.40 |
| raw:icon_seamless | 1095 | +0.39 | 1.13 | 1.13 |
| raw:jma_gsm | 1099 | +0.06 | 1.57 | 1.57 |
| raw:meteofrance_arpege_world | 630 | +1.84 | 2.09 | 2.09 |

CRPSS vs raw: +0.274 [+0.188, +0.374]
CRPSS vs lapse: +0.171 [+0.049, +0.299]
CRPSS vs raw:ecmwf_aifs025_single: +0.149 [-0.035, +0.327]
CRPSS vs raw:gem_global: +0.290 [+0.220, +0.362]
CRPSS vs raw:gfs_seamless: +0.084 [-0.086, +0.271]
CRPSS vs raw:icon_seamless: -0.139 [-0.316, +0.028]
CRPSS vs raw:jma_gsm: +0.182 [+0.007, +0.357]
CRPSS vs raw:meteofrance_arpege_world: +0.407 [+0.318, +0.491]

## td2m (1099 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| gnostiq | 1099 | +1.41 | 2.23 | 1.61 |
| lapse | 1099 | -5.46 | 5.56 | 5.56 |
| raw | 1099 | -5.36 | 5.46 | 5.46 |
| raw:ecmwf_aifs025_single | 1099 | -3.21 | 3.38 | 3.38 |
| raw:gem_global | 1099 | -5.35 | 5.40 | 5.40 |
| raw:gfs_seamless | 1099 | -5.26 | 5.40 | 5.40 |
| raw:icon_seamless | 1095 | -3.07 | 3.44 | 3.44 |
| raw:jma_gsm | 1099 | -7.02 | 7.06 | 7.06 |
| raw:meteofrance_arpege_world | 630 | -4.45 | 4.55 | 4.55 |

CRPSS vs raw: +0.705 [+0.623, +0.762]
CRPSS vs lapse: +0.710 [+0.625, +0.767]
CRPSS vs raw:ecmwf_aifs025_single: +0.523 [+0.395, +0.615]
CRPSS vs raw:gem_global: +0.702 [+0.615, +0.765]
CRPSS vs raw:gfs_seamless: +0.702 [+0.623, +0.754]
CRPSS vs raw:icon_seamless: +0.532 [+0.410, +0.615]
CRPSS vs raw:jma_gsm: +0.772 [+0.711, +0.815]
CRPSS vs raw:meteofrance_arpege_world: +0.646 [+0.546, +0.722]

## Track record: 34 days, day-ahead forecast as the page showed it

High from 11:00 to 17:00 and low from 04:00 to 08:00 local time, over the hours reported (at least 2 in each).

- High, gnostiq: average error 1.18 C, within 1 C on 45% of 29 days
- High, raw: average error 0.81 C, within 1 C on 79% of 29 days
- Low, gnostiq: average error 1.78 C, within 1 C on 38% of 13 days
- Low, raw: average error 2.84 C, within 1 C on 8% of 13 days
- Reports inside Gnostiq's 80% range: 126 of 224 hours (56%)

## Last 7 days, day-ahead forecast against reports

- t2m: report inside Gnostiq's 80% range 32 of 47 times (expect about 80%)
- td2m: report inside Gnostiq's 80% range 30 of 47 times (expect about 80%)

Highs and lows over the reported hours (Africa/Lagos days):

| day | hours | reported | Gnostiq | raw |
|---|---|---|---|---|
| 2026-12-27 | 4 | 30.5 / None | 30.8 / None | 30.4 / None |
| 2026-12-28 | 4 | 27.6 / None | 30.4 / None | 30.3 / None |
| 2026-12-29 | 3 | 30.2 / None | 30.4 / None | 30.2 / None |
| 2026-12-30 | 9 | 30.6 / 14.8 | 31.0 / 17.4 | 30.4 / 19.4 |
| 2026-12-31 | 10 | 30.4 / None | 31.1 / None | 30.7 / None |
| 2027-01-01 | 7 | 31.3 / None | 32.0 / None | 31.1 / None |
| 2027-01-02 | 9 | 31.2 / 16.2 | 32.3 / 16.4 | 31.6 / 17.4 |
