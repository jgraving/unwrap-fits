# unwrap-fits

Model fit snapshots pinned by [jgraving/unwrap](https://github.com/jgraving/unwrap): the Python (PyMC/Bambi) fits its notebooks and paper figures load instead of refitting, the R (brms/CmdStan) fits its R study notebooks load, and the `fit_cache/data_rows/` input tables.

## Provenance

The first 137 files were copied from [jgraving/unwrap-fits-archive](https://github.com/jgraving/unwrap-fits-archive) at commit
`0022b6bbdedd3397f4c4ad8dcb5c0caf30cc2458`, byte-identical and at the same paths, except the beetle LOIO tables, which were in `loio/beetle_light/`. `SHA256SUMS` lists a checksum
for every file here. Run `sha256sum -c SHA256SUMS` to check them.

Added or replaced since:

- the bat vMU fits (`bats_vmu_h2`, `_pooled`, `_null`, `bats_vmu_sd_v1`, `hac_bats_vmu_h2_every2`), refitted with a LogNormal(log 30, 0.5) prior on the between-bat concentration of directions (SD 0.1 before), and their leave-one-bat-out tables in `loio/bat_treatment/`;
- the R bat vMU fit `bats_fit_mix_h2.rds`, refitted with the same LogNormal(log 30, 0.5) prior: 4 chains of 2,000 draws, tune 2,000, seed 123, no divergences, R-hat of at most 1.006 and bulk ESS of at least 703;
- the locust density–order fits (`locust_density_hier*`, `hac_locust_density_hier_*`), refitted with Normal(0, 2) priors on the concentration slopes and HalfNormal(2) on the between-animal SD. `locust_density_hier` holds the same draws as `locust_density_hier_t_densityxt_order`, with the intercepts on Bambi's uncentred scale. The tuning draws are left out.

The earlier versions of these files are in the archive. Both changes are described in jgraving/unwrap#563.

Also added: the zebra fits whose names contain `_spread`, with neighbor alignment as the angular spread of the neighbors' headings (see the Zebra paragraph below), and the rows of their four tables in `fit_cache/data_rows/`. The fits they follow, without `_spread`, are unchanged.

Also added: the R fits of the locust density–order models with a mean direction for each locust, and the R refits on thinned steps (see the `hac_*` section below), from jgraving/unwrap#577.

The archive is read-only. It was named unwrap-fits until 2026-12-22, when this repository (then unwrap-fits-slim)
took over the name, so unwrap-fits commits recorded before that date are in the archive. It also holds the fits this
repository leaves out:

- superseded fits (older zebra model ladders, older bat and zebra versions, superseded thinning refits, screening fits);
- superseded R thinning refits (`hac_r_*`). The ones that the R correlated-steps notebook loads are here;
- the zebra k-nearest-neighbor sweep (`zebra_knn_log_lin_*`). Its results are in unwrap `assets/zebra_knn/`, and `notebooks/zebra_group_escape/knn_sweep.py` refits it;
- the zebra squared-speed and 0.1 m shift sensitivity fits (`zebra_masked5m_k3_log_lin_Q0..Q2`, `_shift0p1_M2`). Their results are in unwrap `assets/zebra-group/` and `assets/zebra_log/`.

Older snapshots are also in [jgraving/unwrap-data](https://github.com/jgraving/unwrap-data)'s history, at the revisions the unwrap figure scripts pin.

The raw study data is in [jgraving/unwrap-data](https://github.com/jgraving/unwrap-data).

Tracking issues: https://github.com/jgraving/unwrap/issues/549, and https://github.com/jgraving/unwrap/issues/551 for the Zenodo archive.

## `fit_cache/` — pinned model fits

- `*.nc` — Python fits (ArviZ InferenceData). A `*.meta.json` sidecar records the formula, the sampler settings, the seed and the SHA-256 fingerprint (`data_sha256`) of the data table the fit was made on. A `*.gate.json` sidecar records the convergence gates, and `*.rows.json.gz` the rows of the fitted table.
- `*.rds` — R (brms/CmdStan) fits.
- `data_rows/<sha256>.json.gz` — rows of the pinned study tables, named by the fingerprint their fits record, so you can check a fit's input exactly.
- File names start with the study: `beetles_*`, `locust_*` (direction choice and density/order), `zebra_*`, `bats_*`, `periwinkles_*`, `periodic_*` and `circular_regression_*`.

Zebra: `zebra_masked5m_k3_log_lin_M0..M4` (and the R `_v1` fits) are the models in use. Their group predictors come from the 3 nearest neighbors. Own speed and neighbor distance are standardized on the log scale, own speed enters as a straight line, and neighbor speed is a shifted geometric mean over the 3 nearest neighbors, `exp(mean(log((d + 0.05 m) / dt)))` (jgraving/unwrap#485). `zebra_masked5m_log_lin_M0..M4` are the same five models on the all-neighbor table (`UNWRAP_ZEBRA_NEIGHBOR_K=all`), for the sensitivity analysis. `zebra_masked5m_k3_log_lin_loio_v1` is the R leave-one-zebra-out cache.

`zebra_masked5m_k3_log_lin_spread_M0..M4` and `zebra_masked5m_log_lin_spread_M0..M4` are the same models with neighbor alignment as the angular spread of the neighbors' headings, `sqrt(2 * (1 - R))` with R their mean resultant length, sign reversed so that larger means more aligned, then standardized. Priors, sampler settings and seed are the same (4 chains x 2,000 draws, tune 2,000, target_accept 0.95, seed 42). Over these ten fits and the two `hac_*_spread_*` refits: 0 divergences, max R-hat 1.0066, min bulk ESS 1,162. `notebooks/zebra_group_escape/alignment_form.py` in jgraving/unwrap compares the final model with the same model on R itself, whose fit (`zebra_masked5m_k3_log_lin_align01_M2`) is on the branch `zebra-align01-fits`. The R versions are `zebra_masked5m_k3_log_lin_spread_M0_v1..M4_v1` and `hac_r_zebra_masked5m_k3_log_lin_spread_M2_every2` (0 divergences, max R-hat 1.0047, min bulk ESS 1,549, min tail ESS 1,662). M0, M1, M3 and M4 do not use alignment, so their R fits were sampled on the table with R itself as the alignment column and kept: every column they use, their Stan code and their Stan data are identical in the two tables. Their stored table hash was updated, and the name and hash they were sampled under are in `carried_from` in their metadata. `zebra_masked5m_k3_log_lin_spread_loio_v1` is their R leave-one-zebra-out cache.

`zebra_before_after_by_flight_integrated` (Python) and `zebra_before_after_by_flight_v1` (R, Stan) are the model of the headings before and after the approach, without the neighbors (`notebooks/zebra_group_escape/before_after.py` in jgraving/unwrap): 4 chains x 2,000 draws, tune 2,000, target_accept 0.95, seed 42. Python: 0 divergences, max R-hat 1.008, min ESS 506. R: 0 divergences, max R-hat 1.009, min ESS 766. Its checks on thinned steps and with other priors are on the branch `zebra-before-after`, which holds the commit that unwrap pins.

New snapshots are added here. Each file is under GitHub's 100 MB limit.

## `fit_cache/hac_*` — refits on thinned steps (serial-dependence appendix)

The trajectory models refitted to every second step of each animal's path: the density–order final fit on both halves, the locust direction-choice bimodal mixture, the bat vMU and the zebra "+ neighbor alignment" model. The five density–order candidates are also refitted to every third step. Each uses the specification, sampler settings and seed of the study's own pinned fit. The thinned tables come from `notebooks/correlated_steps/data.py` in jgraving/unwrap. The locust mixture is the exception: with the study's 1,000 draws per chain it missed the gates on one locust (R-hat 1.030, bulk ESS 158), so it is sampled with 3,000 (R-hat 1.006, ESS 840). The bat snapshot leaves out the per-step `mu`, `kappa` and `p_goal`, which are rebuilt from the stored draws on load.

`hac_zebra_masked5m_k3_log_lin_M2_every2` is the zebra "+ neighbor alignment" model refitted to every second 5 m step. `hac_zebra_masked2m_k3_log_lin_M2` is the same model fitted to all steps of the zebra table rediscretized at 2 m (predictors standardized within the 2 m table), for the step-length section of the appendix. `hac_zebra_masked5m_k3_log_lin_spread_M2_every2` and `hac_zebra_masked2m_k3_log_lin_spread_M2` are the same two refits with neighbor alignment as the angular spread.

### R refits (`hac_r_*`)

The R correlated-steps notebook loads these. All have 4 chains, no divergences and R-hat of at most 1.01.

- `hac_r_locust_density_own_direction_every2` and `_every2_other`: the R locust density × order model (next section) on each half of the steps. `hac_r_locust_density_own_direction_*_every3`: its five predictor sets on every third step. 4,000 draws per chain, max R-hat 1.003, bulk ESS of at least 5,152.
- `hac_r_locust_direction_bimodal_every2`: the locust direction-choice mixture on every second step, copied from the archive. 4,000 draws per chain, max R-hat 1.002, bulk ESS of at least 1,388 on the sorted quantities.
- `hac_r_bats_vmu_h2_every2`: the bat vMU on every second step, with the LogNormal(log 30, 0.5) prior on the between-bat concentration of directions. 2,000 draws per chain, max R-hat 1.007, bulk ESS of at least 748.
- `hac_r_zebra_masked5m_k3_log_lin_spread_M2_every2`: see the Zebra paragraph above.

## `fit_cache/locust_d_*` — R fits of the locust density–order models

- `locust_d_own_direction_log_kappa_{Density_x_Order,Density_Order,Order,Density,Intercept_only}.rds`: the full model with five predictor sets, fitted in Stan with `notebooks_r/locust_marching/own_direction.stan` in jgraving/unwrap. Each locust has its own mean direction, which is integrated out and then drawn. κ has a log link and κ_μ a softplus link. 4 chains of 4,000 draws, tune 2,000, adapt_delta 0.95, seed 123. No divergences, max R-hat 1.003, bulk ESS of at least 1,767 and tail ESS of at least 3,436. They match the Python fits.
- `locust_d_mean_direction.rds`: the simplest model, one mean direction per locust, fitted in brms. No divergences, R-hat 1.002, bulk ESS 3,580, tail ESS 4,740.
- `locust_d_final.rds` and `locust_d_hier_*.rds`: an earlier model in which locusts under one stimulus share a mean direction.

## `fit_cache/beetles_loio_refit_light_without_7.nc` — LOIO exact refit

The beetle light model refitted without beetle 7, whose PSIS LOIO estimate had Pareto k̂ 0.74. It uses the same priors, sampler settings and seed as `beetles_fit` (4 chains × 2,000 draws, seed 42). It had 0 divergences and max R-hat 1.003. It was made by `notebooks/beetle_light_pollution/exact_loio.py` in jgraving/unwrap.

## `fit_cache/beetles_loio_{light,pooled,additive,baseline}.csv` — beetle LOIO tables

Each beetle's leave-one-individual-out ELPD and Pareto k̂ (PSIS) under the four beetle models, for the comparison panel of the beetle figure. Written by `notebooks/beetle_light_pollution/fit.py --loio` in jgraving/unwrap. In the archive, and in this repository before they moved, they are `loio/beetle_light/loio_{light,pooled,additive,baseline}.csv`.

## `fit_cache/bats_vmu_h2_{pooled,null}` — bat treatment codings for LOIO

Two refits of the bat vMU (`bats_vmu_h2`) that differ only in their treatment terms, for the LOIO comparison of treatment codings:

- `bats_vmu_h2_pooled.nc`: one eye-cover indicator (Eye cover, + Magnet and + Anosmia against Control) in place of the three group contrasts in `mu`, `kappa` and the directed weight.
- `bats_vmu_h2_null.nc`: no treatment terms.

They use the same priors, sampler settings and seed as `bats_vmu_h2` (4 chains, tune 2000, draws 4000, target_accept 0.9, seed 123). They were fitted with `notebooks/bat_homing/loio/fit.py` in jgraving/unwrap. Gates (`*.gate.json`): pooled R-hat 1.005, bulk ESS 964, tail ESS 1628, 0 divergences; null R-hat 1.004, bulk ESS 1065, tail ESS 1917, 0 divergences. The between-bat concentration of directions has a LogNormal(log 30, 0.5) prior.

## How to cite

See [`CITATION.bib`](CITATION.bib). Also cite the study and data deposit of each dataset a fit uses (<https://circularstats.org/unwrap/datasets/>).

## License

See `LICENSE` (copied from the archive).
