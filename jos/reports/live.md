# Live check: jos

Forecasts as the page showed them, first issue of each UTC day, scored against station reports from 2026-11-06 to 2026-12-06T07:00Z: NiMet synops (0.1 C) where they exist, airport METARs (whole degrees) otherwise.

Skill is 1 - CRPS/reference; brackets are 95% intervals from resampling whole days. Raw models are scored as single values, so their CRPS is their absolute error.

19 days of forecasts, 108 reports.

## t2m (651 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| gnostiq | 651 | +1.75 | 1.80 | 1.37 |
| lapse | 651 | +0.47 | 1.26 | 1.26 |
| raw | 651 | +0.97 | 1.45 | 1.45 |
| raw:ecmwf_aifs025_single | 642 | +0.53 | 1.36 | 1.36 |
| raw:gem_global | 642 | +2.21 | 2.25 | 2.25 |
| raw:gfs_seamless | 651 | +0.47 | 1.19 | 1.19 |
| raw:icon_seamless | 651 | +0.76 | 1.17 | 1.17 |
| raw:jma_gsm | 642 | +0.04 | 1.48 | 1.48 |
| raw:meteofrance_arpege_world | 359 | +1.77 | 1.81 | 1.81 |

CRPSS vs raw: +0.057 [-0.116, +0.182]
CRPSS vs lapse: -0.090 [-0.318, +0.083]
CRPSS vs raw:ecmwf_aifs025_single: +0.002 [-0.231, +0.189]
CRPSS vs raw:gem_global: +0.396 [+0.342, +0.443]
CRPSS vs raw:gfs_seamless: -0.150 [-0.471, +0.053]
CRPSS vs raw:icon_seamless: -0.167 [-0.280, -0.075]
CRPSS vs raw:jma_gsm: +0.083 [-0.058, +0.191]
CRPSS vs raw:meteofrance_arpege_world: +0.273 [+0.157, +0.376]

## td2m (651 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| gnostiq | 651 | +1.08 | 1.74 | 1.27 |
| lapse | 651 | -5.70 | 5.73 | 5.73 |
| raw | 651 | -5.60 | 5.64 | 5.64 |
| raw:ecmwf_aifs025_single | 642 | -2.31 | 2.70 | 2.70 |
| raw:gem_global | 642 | -6.72 | 6.95 | 6.95 |
| raw:gfs_seamless | 651 | -6.41 | 6.50 | 6.50 |
| raw:icon_seamless | 651 | -3.19 | 3.57 | 3.57 |
| raw:jma_gsm | 642 | -6.08 | 6.31 | 6.31 |
| raw:meteofrance_arpege_world | 359 | -6.04 | 6.05 | 6.05 |

CRPSS vs raw: +0.775 [+0.716, +0.822]
CRPSS vs lapse: +0.779 [+0.717, +0.820]
CRPSS vs raw:ecmwf_aifs025_single: +0.534 [+0.321, +0.655]
CRPSS vs raw:gem_global: +0.819 [+0.770, +0.856]
CRPSS vs raw:gfs_seamless: +0.805 [+0.754, +0.840]
CRPSS vs raw:icon_seamless: +0.645 [+0.505, +0.724]
CRPSS vs raw:jma_gsm: +0.801 [+0.726, +0.844]
CRPSS vs raw:meteofrance_arpege_world: +0.806 [+0.749, +0.843]

## Track record: 14 days, day-ahead forecast as the page showed it

High from 11:00 to 17:00 and low from 04:00 to 08:00 local time, over the hours reported (at least 2 in each).

- High, gnostiq: average error 1.54 C, within 1 C on 20% of 10 days
- High, raw: average error 0.81 C, within 1 C on 90% of 10 days
- Low, gnostiq: average error 2.82 C, within 1 C on 0% of 5 days
- Low, raw: average error 4.08 C, within 1 C on 0% of 5 days
- Reports inside Gnostiq's 80% range: 38 of 86 hours (44%)

## Last 7 days, day-ahead forecast against reports

- t2m: report inside Gnostiq's 80% range 24 of 54 times (expect about 80%)
- td2m: report inside Gnostiq's 80% range 48 of 54 times (expect about 80%)

Highs and lows over the reported hours (Africa/Lagos days):

| day | hours | reported | Gnostiq | raw |
|---|---|---|---|---|
| 2026-11-29 | 10 | 30.6 / None | 32.3 / None | 31.5 / None |
| 2026-11-30 | 9 | 30.8 / 16.2 | 31.9 / 17.9 | 31.0 / 19.3 |
| 2026-12-01 | 10 | 31.0 / 14.8 | 31.9 / 16.8 | 30.7 / 18.2 |
| 2026-12-02 | 4 | None / 13.5 | None / 16.7 | None / 17.8 |
| 2026-12-03 | 8 | 30.0 / None | 31.2 / None | 29.9 / None |
| 2026-12-04 | 8 | 30.0 / None | 31.6 / None | 30.6 / None |
| 2026-12-05 | 4 | 26.4 / None | 29.6 / None | 29.6 / None |
