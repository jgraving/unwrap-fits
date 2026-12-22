# Fits behind the prior and link checks, December 2026

These fits are a record. No notebook or figure loads them. The tables and scripts are in jgraving/unwrap, branch `prior-and-link-checks`, `assets/prior_and_link_checks/`.

`link/`: a log link instead of softplus on the concentration (`link_check.md`).

| File | Fit |
|---|---|
| `od.nc` | locust density × order, log link |
| `beetles.nc`, `beetlesw.nc` | beetles, log link, with matched and with wide priors |
| `beetleswide_sp.nc` | beetles, softplus, with wide priors |
| `bats.nc`, `batsw.nc` | bats, log link, with matched and with wide priors |
| `bats_softplus.nc` | bats, softplus reference (`bat_softplus/bats_vmu_h2.nc` in the report) |
| `failed/dec.nc`, `failed/dec2.nc` | locust decision, log link. **Both failed the sampling checks. Do not use their estimates.** |

`priors/`: wider priors and other link choices (`zebra_comparison.md`, `locust_order_density_comparison.md`).

| File | Fit |
|---|---|
| `zebra_uncapped.nc`, `zebra_c999.nc`, `zebra_raw.nc` | zebra, log link: no cap on the neighbors' alignment, a cap at 0.999, and alignment itself as the predictor |
| `zsp_c99.nc`, `zsp_c999.nc`, `zsp_raw.nc` | zebra, softplus link: caps at 0.99 and 0.999, and alignment itself |
| `locust_0.nc` to `locust_4.nc` | the five locust density–order models, in the order of `MODELS`, with wider concentration priors |
| `failed/locust_final.nc` | density × order, with the final model's sampler settings. **Failed on R-hat. Do not use its estimates.** |

The locust density–order fits give locusts under the same stimulus one shared mean direction. That model has been replaced by one with a mean direction for each locust.
