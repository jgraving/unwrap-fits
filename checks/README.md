# Fits behind the prior and link checks, December 2026

These fits are a record. No notebook or figure loads them, but some check scripts do. The tables and scripts are in jgraving/unwrap, branch `prior-and-link-checks`, `assets/prior_and_link_checks/`.

`link/`: a log link instead of softplus on the concentration (`link_check.md`).

| File | Fit |
|---|---|
| `od.nc` | locust density × order, log link |
| `beetles.nc`, `beetlesw.nc` | beetles, log link, with matched and with wide priors |
| `beetleswide_sp.nc` | beetles, softplus, with wide priors |
| `bats.nc`, `batsw.nc` | bats, log link, with matched and with wide priors |
| `bats_softplus.nc` | bats, softplus reference (`bat_softplus/bats_vmu_h2.nc` in the report) |
| `locust_density_softplus_both.nc`, `locust_density_log_kappa.nc`, `locust_density_log_kappa_mu.nc`, `locust_density_log_both.nc`, `locust_density_log_both_wide.nc` | locust density × order on the steps of 9 body lengths, with the mean directions integrated out: softplus for both concentrations, log for κ only, log for κ_μ only, log for both, and log for both with wide priors. All pass the checks: max R-hat 1.009, min bulk ESS 1,254, min tail ESS 449, no divergences. Loaded by `notebooks/locust_marching/checks/link.py` in jgraving/unwrap |
| `locust_decision_log.nc` | locust decision on the steps of 9 body lengths, log link. Passes all checks: max R-hat 1.0012, min bulk ESS 2,748, min tail ESS 3,734, no divergences. Loaded by `notebooks/locust_decision/checks/link.py` in jgraving/unwrap |
| `failed/dec.nc`, `failed/dec2.nc` | locust decision on the earlier steps of 6 body lengths, log link. **Both failed the sampling checks. Do not use their estimates.** |

`priors/`: wider priors and other link choices (`zebra_comparison.md`, `locust_order_density_comparison.md`).

| File | Fit |
|---|---|
| `zebra_uncapped.nc`, `zebra_c999.nc`, `zebra_raw.nc` | zebra, log link: no cap on the neighbors' alignment, a cap at 0.999, and alignment itself as the predictor |
| `zsp_c99.nc`, `zsp_c999.nc`, `zsp_raw.nc` | zebra, softplus link: caps at 0.99 and 0.999, and alignment itself |
| `locusts_bimodal_direction_prior_0.3.nc` | as the next one, with two directions per locust. Passes all checks: max R-hat 1.003, min bulk ESS 2,880, min tail ESS 2,752, no divergences. Loaded by the same script |
| `locusts_unimodal_direction_prior_0.3.nc` | locust decision on the steps of 9 body lengths, one direction per locust, with SD 0.3 instead of 0.1 for the log concentration of the locusts' directions. Passes all checks: max R-hat 1.005, min bulk ESS 593, min tail ESS 956, no divergences. Loaded by `notebooks/locust_decision/checks/direction_prior.py` in jgraving/unwrap |
| `failed/locusts_unimodal_direction_prior_0.5.nc`, `failed/locusts_bimodal_direction_prior_0.5.nc` | the same with SD 0.5, for one and for two directions per locust. **Neither passes the checks**: 4 divergences for one direction, and max R-hat 1.035 and min bulk ESS 167 for two. Loaded by the same script, which reports that they miss the checks |
| `locust_0.nc` to `locust_4.nc` | the five locust density–order models, in the order of `MODELS`, with wider concentration priors |
| `failed/locust_final.nc` | density × order, with the final model's sampler settings. **Failed on R-hat. Do not use its estimates.** |

The locust density–order fits give locusts under the same stimulus one shared mean direction. That model has been replaced by one with a mean direction for each locust.

`autoregression/`: an autoregressive model of the marching locusts, on the steps of 9 body lengths. Written and loaded by `notebooks/locust_marching/checks/autoregression.py` in jgraving/unwrap.

| File | Fit |
|---|---|
| `locusts.nc` | density × order with a pull toward the previous heading. Passes all checks: max R-hat 1.005, min bulk ESS 1,361, min tail ESS 1,171, no divergences |
| `every_7th_step_0.nc` to `every_7th_step_6.nc` | the study's density × order model on every 7th step, from each of the first 7 steps. All pass the checks: max R-hat 1.010, min bulk ESS 1,372, min tail ESS 1,712, no divergences |
| `simulated_123.nc` to `simulated_126.nc` | the autoregressive model on data simulated from it, one seed each. All pass the checks: max R-hat 1.010, min bulk ESS 475, min tail ESS 579, no divergences |

The posteriors leave out the standardized offsets, which follow from the other parameters, and are stored as float32.
