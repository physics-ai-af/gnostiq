# Live check: jos

Forecasts as the page showed them, first issue of each UTC day, scored against station reports from 2026-11-26 to 2026-12-26T10:00Z: NiMet synops (0.1 C) where they exist, airport METARs (whole degrees) otherwise.

Skill is 1 - CRPS/reference; brackets are 95% intervals from resampling whole days. Raw models are scored as single values, so their CRPS is their absolute error.

37 days of forecasts, 169 reports.

## t2m (1197 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| gnostiq | 1197 | +1.64 | 1.76 | 1.33 |
| lapse | 1197 | +0.61 | 1.43 | 1.43 |
| raw | 1197 | +1.11 | 1.64 | 1.64 |
| raw:ecmwf_aifs025_single | 1197 | +0.50 | 1.43 | 1.43 |
| raw:gem_global | 1197 | +1.87 | 2.01 | 2.01 |
| raw:gfs_seamless | 1197 | +0.49 | 1.30 | 1.30 |
| raw:icon_seamless | 1194 | +0.53 | 1.12 | 1.12 |
| raw:jma_gsm | 1197 | -0.02 | 1.53 | 1.53 |
| raw:meteofrance_arpege_world | 680 | +1.78 | 1.98 | 1.98 |

CRPSS vs raw: +0.192 [+0.106, +0.293]
CRPSS vs lapse: +0.072 [-0.049, +0.209]
CRPSS vs raw:ecmwf_aifs025_single: +0.070 [-0.084, +0.230]
CRPSS vs raw:gem_global: +0.341 [+0.270, +0.412]
CRPSS vs raw:gfs_seamless: -0.019 [-0.190, +0.161]
CRPSS vs raw:icon_seamless: -0.184 [-0.337, -0.035]
CRPSS vs raw:jma_gsm: +0.136 [-0.012, +0.278]
CRPSS vs raw:meteofrance_arpege_world: +0.359 [+0.292, +0.433]

## td2m (1197 cases)

| system | n | bias | MAE | CRPS |
|---|---|---|---|---|
| gnostiq | 1197 | +0.91 | 1.84 | 1.32 |
| lapse | 1197 | -5.65 | 5.74 | 5.74 |
| raw | 1197 | -5.55 | 5.64 | 5.64 |
| raw:ecmwf_aifs025_single | 1197 | -2.95 | 3.16 | 3.16 |
| raw:gem_global | 1197 | -6.29 | 6.43 | 6.43 |
| raw:gfs_seamless | 1197 | -5.80 | 5.95 | 5.95 |
| raw:icon_seamless | 1194 | -3.25 | 3.54 | 3.54 |
| raw:jma_gsm | 1197 | -6.66 | 6.79 | 6.79 |
| raw:meteofrance_arpege_world | 680 | -5.35 | 5.38 | 5.38 |

CRPSS vs raw: +0.765 [+0.723, +0.800]
CRPSS vs lapse: +0.769 [+0.731, +0.800]
CRPSS vs raw:ecmwf_aifs025_single: +0.581 [+0.499, +0.646]
CRPSS vs raw:gem_global: +0.794 [+0.756, +0.823]
CRPSS vs raw:gfs_seamless: +0.778 [+0.743, +0.808]
CRPSS vs raw:icon_seamless: +0.627 [+0.552, +0.686]
CRPSS vs raw:jma_gsm: +0.805 [+0.772, +0.831]
CRPSS vs raw:meteofrance_arpege_world: +0.761 [+0.708, +0.802]

## Track record: 27 days, day-ahead forecast as the page showed it

High from 11:00 to 17:00 and low from 04:00 to 08:00 local time, over the hours reported (at least 2 in each).

- High, gnostiq: average error 1.27 C, within 1 C on 38% of 21 days
- High, raw: average error 0.88 C, within 1 C on 81% of 21 days
- Low, gnostiq: average error 1.85 C, within 1 C on 36% of 11 days
- Low, raw: average error 2.83 C, within 1 C on 9% of 11 days
- Reports inside Gnostiq's 80% range: 92 of 174 hours (53%)

## Last 7 days, day-ahead forecast against reports

- t2m: report inside Gnostiq's 80% range 35 of 48 times (expect about 80%)
- td2m: report inside Gnostiq's 80% range 36 of 48 times (expect about 80%)

Highs and lows over the reported hours (Africa/Lagos days):

| day | hours | reported | Gnostiq | raw |
|---|---|---|---|---|
| 2026-12-19 | 6 | 28.0 / None | 29.6 / None | 29.0 / None |
| 2026-12-20 | 7 | 30.2 / 14.4 | 29.8 / 15.4 | 30.3 / 16.1 |
| 2026-12-21 | 5 | 31.2 / 15.8 | 31.3 / 16.2 | 30.4 / 16.8 |
| 2026-12-23 | 6 | 31.2 / None | 31.7 / None | 30.6 / None |
| 2026-12-24 | 8 | 31.0 / 17.5 | 31.4 / 18.0 | 30.0 / 18.7 |
| 2026-12-25 | 8 | 29.6 / None | 31.2 / None | 30.7 / None |
| 2026-12-26 | 5 | None / 15.0 | None / 17.5 | None / 18.1 |
