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

- the locust fits of both studies, refitted on steps of 9 body lengths. The old steps were 6 body lengths long and cut out loops of the path, because each step ended at the recorded point nearest to the step length instead of where the path first crosses it. The data now have 19,015 steps of 454 locusts for order and density, and 2,383 steps of 51 locusts for the direction choice. Models, priors and seeds are unchanged, except in the direction choice fits. There the prior SD of the log concentration of the locusts' directions around the population's is now 0.3 instead of 0.1, because the model with one direction per locust did not converge with 0.1 (R-hat 1.54). With 0.3 all three Python fits converge without divergences: `locust_direction_bimodal` (max R-hat 1.003, min ESS 2,752), `locust_direction_unimodal` (1.005, 593) and `hac_locust_direction_bimodal_every2` (1.005, 1,482). The Python fits with 0.1 are in the history at be216586. The sampler settings are unchanged too, except in the Python direction choice fits, which now have 4,000 tuning steps and 4,000 draws per chain (2,000 and 1,000 before, 3,000 draws on every second step). The files replaced are `locust_direction_*`, `locust_mix_*`, `locust_density_own_direction_*` (without `_ta95` and `_log_*`), `locust_density_individual_direction*`, `locust_density_mean_direction`, `locust_d_own_direction_log_kappa_*`, `locust_d_mean_direction` and the thinned refits `hac_*locust*` of these models. The versions on the old steps are in the history of this repository at fd963d6. See jgraving/unwrap#661.

These locust files are still on the old steps, and no figure or notebook result uses them: `locust_density_hier*`, `hac_locust_density_hier_*`, `locust_d_final`, `locust_d_hier_*`, the `_ta95` and `_log_*` tests, `hac_locust_density_own_direction_t_densityxt_order_every2` (sampled directions) and the locust fits in `checks/`.

Also added: `checks/`, the fits behind the December 2026 prior and link checks, and a hidden Markov model of the bat flights in `checks/bat_hmm/` (see `checks/README.md`). The check scripts in jgraving/unwrap load some of them. No notebook or figure does.

Also added: the zebra fits whose names contain `_spread`, with neighbor alignment as the angular spread of the neighbors' headings (see the Zebra paragraph below), and the rows of their four tables in `fit_cache/data_rows/`. The fits they follow, without `_spread`, are unchanged.

Also added: the R fits of the locust density–order models with a mean direction for each locust, and the R refits on thinned steps (see the `hac_*` section below), from jgraving/unwrap#577.

Also added: `bats_vmu_bambi`, the bat von Mises–uniform mixture sampled in Bambi, kept as a check. The bat notebook and the paper use `bats_vmu_h2`, sampled from the same model written in PyMC. The two agree to within sampling noise (`bat_homing/checks/bambi_refit.py` in jgraving/unwrap). Same priors, sampler settings and seed: 4 chains of 4,000 draws, tune 2,000, target_accept 0.9, seed 123, sampled with nutpie on the JAX backend. 0 divergences, max R-hat 1.0015, min bulk ESS 2,583, min tail ESS 2,250.

Also added: `zebra_consensus_*`, the zebra fits that separate following the neighbors from keeping to the previous heading (see the Zebra paragraphs below), and the rows of their three tables in `fit_cache/data_rows/`.

The archive is read-only. It was named unwrap-fits until 2026-12-22, when this repository (then unwrap-fits-slim)
took over the name, so unwrap-fits commits recorded before that date are in the archive. It also holds the fits this
repository leaves out:

- superseded fits (older zebra model ladders, older bat and zebra versions, superseded thinning refits, screening fits);
- superseded R thinning refits (`hac_r_*`). The ones that the R correlated-steps notebook loads are here;
- the zebra k-nearest-neighbor sweep (`zebra_knn_log_lin_*`). Its results are in unwrap `assets/zebra_knn/`, and `notebooks/zebra_group_escape/checks/neighbors.py` refits it;
- the zebra squared-speed and 0.1 m shift sensitivity fits (`zebra_masked5m_k3_log_lin_Q0..Q2`, `_shift0p1_M2`). Their results are in unwrap `assets/zebra-group/` and `assets/zebra_log/`.

Older snapshots are also in [jgraving/unwrap-data](https://github.com/jgraving/unwrap-data)'s history, at the revisions the unwrap figure scripts pin.

The raw study data is in [jgraving/unwrap-data](https://github.com/jgraving/unwrap-data).

Tracking issues: https://github.com/jgraving/unwrap/issues/549, and https://github.com/jgraving/unwrap/issues/551 for the Zenodo archive.

## `fit_cache/` — pinned model fits

- `*.nc` — Python fits (ArviZ InferenceData). A `*.meta.json` sidecar records the formula, the sampler settings, the seed and the SHA-256 fingerprint (`data_sha256`) of the data table the fit was made on. A `*.gate.json` sidecar records the convergence gates, and `*.rows.json.gz` the rows of the fitted table.
- `*.rds` — R (brms/CmdStan) fits.
- `data_rows/<sha256>.json.gz` — rows of the pinned study tables, named by the fingerprint their fits record, so you can check a fit's input exactly.
- File names start with the study: `beetles_*`, `locust_*` (direction choice and density/order), `zebra_*`, `bats_*`, `periwinkles_*`, `periodic_*` and `circular_regression_*`.

Bats: `bats_fit_mix_eyes.rds` (one effect of the covered eyes) and `bats_fit_mix_none.rds` (no treatment effect) are the R versions of `bats_vmu_h2_pooled` and `bats_vmu_h2_null`, with the priors and sampler settings of `bats_fit_mix_h2.rds`: no divergences, R-hat of at most 1.007 and bulk ESS of at least 614. The model without a treatment effect samples the mean direction of each bat directly, because the same model with offsets from the population direction did not converge (R-hat 1.021, bulk ESS 266).

Beetles: `beetles_no_treatment_fit_r`, `beetles_turn_fit_r` and `beetles_per_treatment_fit_r` are the R versions of the three simpler models on the beetle page (no treatment effect; a direction with the light off plus a turn, both varying between beetles; a separate direction per treatment). The full model is `beetles_light_fit_r`.

Black bears: `periodic_black_bear_hour_fit` (the hour as a number), `periodic_black_bear_one_cycle_fit` (one daily cycle) and `periodic_black_bear_fit` (two cycles) are the three models on the page about periodic predictors, in Python (`.nc`) and R (`.rds`).

Zebra: `zebra_masked5m_k3_log_lin_M0..M4` (and the R `_v1` fits) are the models in use. Their group predictors come from the 3 nearest neighbors. Own speed and neighbor distance are standardized on the log scale, own speed enters as a straight line, and neighbor speed is a shifted geometric mean over the 3 nearest neighbors, `exp(mean(log((d + 0.05 m) / dt)))` (jgraving/unwrap#485). `zebra_masked5m_log_lin_M0..M4` are the same five models on the all-neighbor table (`UNWRAP_ZEBRA_NEIGHBOR_K=all`), for the sensitivity analysis. `zebra_masked5m_k3_log_lin_loio_v1` is the R leave-one-zebra-out cache.

`zebra_masked5m_k3_log_lin_spread_M0..M4` and `zebra_masked5m_log_lin_spread_M0..M4` are the same models with neighbor alignment as the angular spread of the neighbors' headings, `sqrt(2 * (1 - R))` with R their mean resultant length, sign reversed so that larger means more aligned, then standardized. Priors, sampler settings and seed are the same (4 chains x 2,000 draws, tune 2,000, target_accept 0.95, seed 42). Over these ten fits and the two `hac_*_spread_*` refits: 0 divergences, max R-hat 1.0066, min bulk ESS 1,162. `notebooks/zebra_group_escape/checks/alignment_measure.py` in jgraving/unwrap compares the final model with the same model on R itself, whose fit (`zebra_masked5m_k3_log_lin_align01_M2`) is on the branch `zebra-align01-fits`. The R versions are `zebra_masked5m_k3_log_lin_spread_M0_v1..M4_v1` and `hac_r_zebra_masked5m_k3_log_lin_spread_M2_every2` (0 divergences, max R-hat 1.0047, min bulk ESS 1,549, min tail ESS 1,662). M0, M1, M3 and M4 do not use alignment, so their R fits were sampled on the table with R itself as the alignment column and kept: every column they use, their Stan code and their Stan data are identical in the two tables. Their stored table hash was updated, and the name and hash they were sampled under are in `carried_from` in their metadata. `zebra_masked5m_k3_log_lin_spread_loio_v1` is their R leave-one-zebra-out cache.

`zebra_before_after_by_flight_integrated` (Python) and `zebra_before_after_by_flight_v2` (R) are the model of the headings before and after the approach, without the neighbors (`notebooks/zebra_group_escape/before_after.py` in jgraving/unwrap), written with the custom families `GroupedVonMises` (Bambi) and `grouped_von_mises` (brms), which integrate out each zebra's mean direction. The mean directions of the flights have the prior Normal(0, 2π), which is uniform once wrapped onto the circle. 4 chains x 2,000 draws, tune 2,000, target_accept 0.95, seed 42. Python: 0 divergences, max R-hat 1.0068, min bulk ESS 742, min tail ESS 2,089. R: 0 divergences, max R-hat 1.0033, min bulk ESS 802, min tail ESS 1,643. The earlier fits, written in PyMC and Stan (`zebra_before_after_by_flight_v1` in R), are in the history at 31355df. The checks on thinned steps and with other priors, sampled with that PyMC model, are on the branch `zebra-before-after`.

`zebra_consensus_*` are fits from `notebooks/zebra_group_escape/checks/consensus.py` in jgraving/unwrap, all to the same 5,652 steps with a directly preceding step. The neighbors are measured during the step (`same`), in the last half second before it (`just_before`) or during the previous step (`before`). `approach_only` is the Bambi model of following the neighbor direction, and `marginal` the Bambi model without predictors (`before_after.py` in the study folder): a marginal von Mises model on one row per zebra and period, in which each zebra has its own mean direction around the group direction of its flight and period. The others are PyMC models in which each heading is drawn toward the neighbors and toward the zebra's own previous heading: `consensus` uses the neighbor direction, `following` is `consensus` without the previous heading and `persistence` without the neighbor direction, `neighbors` the heading of each neighbor, and `predictors` adds the zebra's speed, the neighbors' speed and the neighbor distance. `speed` and `neighbor_speed` are `predictors` with only the first one or two of them. `persistence_speed` is `speed` without the neighbor direction, and `following_speed` is `speed` without the neighbor alignment. `_course` adds the group direction, one for each flight and period. `full` is the full model of the study: `predictors_course` with the neighbor alignment as a predictor of following (the angular spread of the neighbors' headings) instead of a factor R. It was sampled as the variant `alignment_spread` of `checks/full_model.py`. `zebra_consensus_same` is the "+ neighbor alignment" model on the same steps, from `previous_heading.py` in the same folder. 4 chains x 2,000 draws, tune 2,000, target_accept 0.95, seed 42, sampled with NumPyro (`marginal` with PyMC's own NUTS). Over these sixteen fits: 0 divergences, max R-hat 1.0039, min bulk ESS 939. In `marginal`, the directions drift through full turns, so check them on the circle. The standardized offsets of each zebra (`*_z`) are left out of the PyMC consensus fits. They are `(*_zebra - mean) / *_sd`.

`zebra_full_model_2m_steps` and `zebra_full_model_every_2nd_step` are the model `zebra_consensus_same_predictors_course` fitted to other steps, from `notebooks/zebra_group_escape/checks/full_model.py` in jgraving/unwrap (variants `step2m` and `every2_0`): all 15,337 steps of 2 m with a directly preceding step, and every second 5 m step from the first one of each uninterrupted sequence (2,882 steps). The previous heading is always that of the step right before. Priors, sampler settings and seed are the same. Over the two fits: 0 divergences, max R-hat 1.0053, min bulk ESS 1,124. The `*_z` offsets are left out here too, and the rows of both tables are in `fit_cache/data_rows/`.

`zebra_consensus_same_{approach_only,consensus,following_course,consensus_course,neighbors_course,speed_course,neighbor_speed_course,predictors_course}_v1.rds` are the R versions of those models, fitted in brms with `notebooks_r/zebra_group_escape/consensus.R` in jgraving/unwrap to the same 5,652 steps, with the same priors. 4 chains of 2,000 draws, tune 2,000, adapt_delta 0.95, seed 42. Over these eight fits: 0 divergences, max R-hat 1.0042, min bulk ESS 1,879, min tail ESS 2,103. The estimates match the Python fits.

The other zebra fits whose names contain `_spread` are checks of the final model, pinned by the scripts in `notebooks/zebra_group_escape/checks/` in jgraving/unwrap: other numbers of neighbors (`_k2_` to `_k12_`), the 3 nearest neighbors for the group heading only (`_head3_`) or for the concentration predictors only (`_conc3_`), a curve for speed (`_spread_Q2`), a softplus link (`_softplus_`), and neighbors at an earlier step (`_lag*`) with the matching fits on the same steps (`_same*`).

New snapshots are added here. Each file is under GitHub's 100 MB limit.

## Locust density–order models with a mean direction for each locust

jgraving/unwrap reports the fits with the locusts' mean directions integrated out (`*_integrated`) and uses the sampled ones as a check. The full locust density–order models (`locust_density_own_direction_*`), their thinned refits (`hac_locust_density_own_direction_*_integrated_every*`) and the two Bambi models (`locust_density_individual_direction*`) have a log link on κ, the concentration of a locust's headings, and softplus on κ_μ, the agreement between locusts. Priors on the log scale: intercept Normal(log 2, 0.5), slopes and interaction Normal(0, 1), between-locust SD HalfNormal(1). The files keep their names, so the softplus versions are in the history at bb98cb27. `hac_locust_density_own_direction_t_densityxt_order_every2` (sampled directions, every second step) was not refitted and still has the softplus link. Gate results on the steps of 9 body lengths:

| Fit | Divergences | Max R-hat | Min bulk ESS | Min tail ESS | Gate |
| --- | --- | --- | --- | --- | --- |
| `locust_density_own_direction_t_densityxt_order_integrated` | 0 | 1.0064 | 931 | 1,341 | passed |
| `locust_density_own_direction_t_densitypt_order_integrated` | 0 | 1.0058 | 1,307 | 1,562 | passed |
| `locust_density_own_direction_t_order_integrated` | 0 | 1.0067 | 1,483 | 1,700 | passed |
| `locust_density_own_direction_t_density_integrated` | 0 | 1.0054 | 1,203 | 1,023 | passed |
| `locust_density_own_direction_intercept_integrated` | 0 | 1.0067 | 1,207 | 1,161 | passed |
| `locust_density_own_direction_t_density` | 1 | 1.006 | 999 | 1,906 | **not passed** |
| `locust_density_own_direction_t_densitypt_order` | 0 | 1.0050 | 1,017 | 2,158 | passed |
| `locust_density_own_direction_t_densityxt_order` | 0 | 1.003 | ≥ 1,923 | ≥ 1,923 | passed |
| `locust_density_own_direction_t_order` | 0 | 1.005 | 1,359 | 2,564 | passed |
| `locust_density_own_direction_intercept` | 0 | 1.003 | 655 | 1,744 | passed |
| `hac_locust_density_own_direction_t_densitypt_order_integrated_every3` | 0 | 1.007 | 1,318 | 1,869 | passed |
| `hac_locust_density_own_direction_t_densityxt_order_integrated_every2` | 0 | 1.005 | 1,300 | 1,811 | passed |
| `hac_locust_density_own_direction_t_densityxt_order_integrated_every2_other` | 0 | 1.0082 | 1,317 | 1,576 | passed |
| `hac_locust_density_own_direction_t_densityxt_order_integrated_every3` | 0 | 1.006 | 1,281 | 1,632 | passed |
| `hac_locust_density_own_direction_intercept_integrated_every3` | 0 | 1.008 | 1,343 | 1,288 | passed |
| `hac_locust_density_own_direction_t_density_integrated_every3` | 0 | 1.005 | 950 | 1,412 | passed |
| `hac_locust_density_own_direction_t_order_integrated_every3` | 0 | 1.006 | 1,254 | 1,809 | passed |
| `locust_density_individual_direction` | 0 | 1.004 | ≥ 1,540 | ≥ 1,540 | passed |
| `locust_density_individual_direction_by_order` | 0 | 1.0024 | 1,937 | 4,000 | passed |
<!-- rows -->

`locust_density_own_direction_t_density` has 1 divergent transition in 12,000 draws and so does not pass. It is kept as it is, because it only checks the integrated fit, which passes and is the one reported.

### Leave-one-locust-out scores (`loio/locust_density/`)

One table per fit with each of the 454 locusts' ELPD (`elpd_i`) and Pareto k, written by `posthoc.own_direction_group_loo` in jgraving/unwrap. Differences are paired, from the first row.

| Fit | ELPD | Difference | SE | Max Pareto k |
| --- | --- | --- | --- | --- |
| `locust_density_own_direction_t_densityxt_order_integrated` | −25,404.62 | – | – | 0.33 |
| `locust_density_own_direction_t_densitypt_order_integrated` | −25,416.60 | −11.98 | 6.00 | 0.20 |
| `locust_density_own_direction_t_order_integrated` | −25,427.88 | −23.26 | 8.84 | 0.23 |
| `locust_density_own_direction_t_density_integrated` | −25,593.59 | −188.97 | 19.05 | 0.34 |
| `locust_density_own_direction_intercept_integrated` | −25,606.47 | −201.85 | 19.52 | 0.11 |
| `locust_density_individual_direction_by_order` | −25,411.38 | −6.76 | 5.63 | 0.37 |
| `locust_density_individual_direction` | −25,477.16 | −72.54 | 12.21 | 0.24 |
| `locust_density_own_direction_t_densityxt_order` | −25,404.74 | −0.12 | 0.09 | 0.32 |
| `locust_density_own_direction_t_densitypt_order` | −25,416.71 | −12.09 | 6.00 | 0.27 |
| `locust_density_own_direction_t_order` | −25,427.93 | −23.30 | 8.85 | 0.21 |
| `locust_density_own_direction_t_density` | −25,593.63 | −189.01 | 19.05 | 0.14 |
| `locust_density_own_direction_intercept` | −25,606.49 | −201.86 | 19.53 | 0.16 |

Every third step:

| Fit | ELPD | Difference | SE | Max Pareto k |
| --- | --- | --- | --- | --- |
| `hac_locust_density_own_direction_t_densityxt_order_integrated_every3` | −9,179.51 | – | – | 0.29 |
| `hac_locust_density_own_direction_t_densitypt_order_integrated_every3` | −9,187.38 | −7.87 | 4.76 | 0.27 |
| `hac_locust_density_own_direction_t_order_integrated_every3` | −9,195.77 | −16.26 | 6.99 | 0.28 |
| `hac_locust_density_own_direction_t_density_integrated_every3` | −9,331.77 | −152.27 | 17.29 | 0.31 |
| `hac_locust_density_own_direction_intercept_integrated_every3` | −9,342.28 | −162.77 | 17.60 | 0.19 |

Every second step, and the other half of the steps, which 5 locusts don't have. The two are fits of different data, so their scores can't be compared.

| Fit | Locusts | ELPD | Max Pareto k |
| --- | --- | --- | --- |
| `hac_locust_density_own_direction_t_densityxt_order_integrated_every2` | 454 | −13,278.78 | 0.34 |
| `hac_locust_density_own_direction_t_densityxt_order_integrated_every2_other` | 449 | −12,858.17 | 0.33 |

The tables of the `_ta95` tests are still on steps of 6 body lengths.

### Tests with target_accept 0.95 (`*_ta95`)

Not used in the study. The two full models that miss the gate with 1 divergent transition were each sampled once more with target_accept 0.95 instead of 0.9 and nothing else changed (same model, priors, data, tuning, draws and seed 123). The 0.9 fits are kept as they are.

| Fit | Divergences | Max R-hat | Min bulk ESS | Min tail ESS | Gate |
| --- | --- | --- | --- | --- | --- |
| `locust_density_own_direction_t_density_ta95` | 5 | 1.0037 | 881 | 1,273 | **not passed** |
| `locust_density_own_direction_intercept_ta95` | 0 | 1.0037 | 930 | 2,337 | passed |
<!-- ta95 rows -->

In the density-only test the 5 divergent transitions are all in one chain, within 15 draws (82 to 96). The parameter means are within 0.1 posterior SDs of the 0.9 fit and the SDs within 3%. The leave-one-locust-out score is 0.1 higher (SE 0.2). In the intercept-only test the means are also within 0.1 posterior SDs and the SDs within 3%, and the score is 0.1 higher (SE 0.1).

## `fit_cache/locust_density_own_direction_*` — locust density–order models with sampled directions

The density–order model with a mean direction sampled for each locust (`own_direction_model(df, rhs)` in `notebooks/locust_marching/models.py` of jgraving/unwrap). Each fit has 4 chains with 2,000 tuning steps and 3,000 draws, sampled with nutpie (low-rank mass matrix, target_accept 0.9, seed 123).

- `locust_density_own_direction_t_densityxt_order.nc` (density × order)
- `locust_density_own_direction_t_order.nc` (order only)
- `locust_density_own_direction_t_densitypt_order.nc` (density + order)
- `locust_density_own_direction_t_density.nc` (density only)
- `locust_density_own_direction_intercept.nc` (intercept only)
- `locust_density_own_direction_t_densityxt_order_integrated.nc` (density × order with the directions integrated out, 1,000 draws): the reported density × order fit.
- `locust_density_own_direction_{t_densitypt_order,t_order,t_density,intercept}_integrated.nc`: the other four predictor sets with the directions integrated out, with the same settings, also reported. `notebooks/locust_marching/checks/integrated_directions.py` in jgraving/unwrap compares all five with the sampled fits.

## `fit_cache/locust_direction_*` and `locust_mix_*` — locust direction choice

The models with one and with two preferred directions, in Python (`locust_direction_{unimodal,bimodal}.nc`) and R (`locust_mix_{unimodal,bimodal}.rds`), fitted to 2,383 steps of 51 locusts. No divergences in the fits below. The prior SD of the log concentration of the locusts' directions around the population's is 0.3. Two directions: max R-hat 1.003 on the sorted quantities in Python and R. One direction in Python: max R-hat 1.005, min bulk ESS 593. That model mixes slowly: sampled again with seeds 1, 2 and 3 it passed with the first two and missed the R-hat limit of 1.01 with the third (1.013, no divergences). Two directions passed with every seed. One direction in R: max R-hat 1.004, min bulk ESS 2,350, min tail ESS 1,667. The R fit samples each locust's direction itself, around the population's, with a term that keeps the sampled angles within about seven turns and is the same constant at every angle when summed over whole turns. The model on the circle is the same as in Python, and the estimates agree within 0.1 posterior SD. In this form it also passed with seeds 1, 2 and 3. Written with offsets, as before, the R fit does not converge, because the offsets drift through many full turns.

## `fit_cache/locust_density_individual_direction*` — locust density–order models with a mean direction for each locust, in Bambi

`individual_direction_model(df, by_order)` in `notebooks/locust_marching/models.py` of jgraving/unwrap: a plain Bambi formula with no direction intercept, so each group effect is a locust's mean direction itself. The concentration of the headings depends on density × order in both. 4 chains, 2,000 tuning steps, 3,000 draws, seed 123.

- `locust_density_individual_direction`: one agreement between the locusts' mean directions for all stimuli, and an estimated population direction.
- `locust_density_individual_direction_by_order`: one agreement for each order level, with the population direction fixed at 0, the direction of the march.

The files leave out `kappa_1|animal_id`, which is `kappa_1|animal_id_offset` times `kappa_1|animal_id_sigma`, to stay under 100 MB each.

## `fit_cache/locust_density_mean_direction` — locust density–order model of one mean direction per locust

The simple first model of the density–order study: density × order on the direction and concentration of one mean direction per locust, with no random effects (`mean_direction_model` in `notebooks/locust_marching/models.py`). 4 chains, 2,000 tuning steps, 1,000 draws, seed 123. It passes the study's gates: 0 divergences, max R-hat 1.002, min bulk ESS 5,240, min tail ESS 2,522.

## `fit_cache/hac_*` — refits on thinned steps (serial-dependence appendix)

The trajectory models refitted to every second step of each animal's path: the density–order final fit on both halves, the locust direction-choice bimodal mixture, the bat vMU and the zebra "+ neighbor alignment" model. The five density–order candidates are also refitted to every third step. Each uses the specification, sampler settings and seed of the study's own pinned fit. The thinned tables come from `notebooks/correlated_steps/data.py` in jgraving/unwrap. On every second step the locust mixture has no divergences and a max R-hat of 1.003. The bat snapshot leaves out the per-step `mu`, `kappa` and `p_goal`, which are rebuilt from the stored draws on load.

`hac_zebra_masked5m_k3_log_lin_M2_every2` is the zebra "+ neighbor alignment" model refitted to every second 5 m step. `hac_zebra_masked2m_k3_log_lin_M2` is the same model fitted to all steps of the zebra table rediscretized at 2 m (predictors standardized within the 2 m table), for the step-length section of the appendix. `hac_zebra_masked5m_k3_log_lin_spread_M2_every2` and `hac_zebra_masked2m_k3_log_lin_spread_M2` are the same two refits with neighbor alignment as the angular spread.

### R refits (`hac_r_*`)

The R correlated-steps notebook loads these. All have 4 chains, no divergences and R-hat of at most 1.01.

- `hac_r_locust_density_own_direction_every2` and `_every2_other`: the R locust density × order model (next section) on each half of the steps. `hac_r_locust_density_own_direction_*_every3`: its five predictor sets on every third step. 4,000 draws per chain, max R-hat 1.006.
- `hac_r_locust_direction_bimodal_every2`: the locust direction-choice mixture on every second step, 4,000 draws per chain, max R-hat 1.002 on the sorted quantities, bulk ESS of at least 2,204, no divergences. Same prior SD of 0.3 as the full fit.
- `hac_r_bats_vmu_h2_every2`: the bat vMU on every second step, with the LogNormal(log 30, 0.5) prior on the between-bat concentration of directions. 2,000 draws per chain, max R-hat 1.007, bulk ESS of at least 748.
- `hac_r_zebra_masked5m_k3_log_lin_spread_M2_every2`: see the Zebra paragraph above.

## `fit_cache/locust_d_*` — R fits of the locust density–order models

- `locust_d_own_direction_log_kappa_{Density_x_Order,Density_Order,Order,Density,Intercept_only}.rds`: the full model with five predictor sets, fitted in Stan with `notebooks_r/locust_marching/own_direction.stan` in jgraving/unwrap. Each locust has its own mean direction, which is integrated out and then drawn. κ has a log link and κ_μ a softplus link. 4 chains of 4,000 draws, tune 2,000, adapt_delta 0.95, seed 123. No divergences, max R-hat 1.006 and bulk ESS of at least 916. They match the Python fits.
- `locust_d_mean_direction.rds`: the simplest model, one mean direction per locust, fitted in brms. No divergences, R-hat of at most 1.006 and bulk ESS of at least 916.
- `locust_d_final.rds` and `locust_d_hier_*.rds`: an earlier model in which locusts under one stimulus share a mean direction.

`hac_locust_density_own_direction_t_densityxt_order_every2` is the density × order model with a sampled direction for each locust, refitted to every second step (11,988 of the old steps, 444 locusts, the same rows as `hac_locust_density_hier_every2`) with 3,000 draws. It passes the gates: 0 divergences, max R-hat 1.004, min bulk ESS 2,046, min tail ESS 738.

## `fit_cache/beetles_loio_refit_light_without_7.nc` — LOIO exact refit

The additive beetle model (`beetles_fit`: light as separate effects on direction and concentration, called `additive` in the current tables and `light` when this file was made) refitted without beetle 7, whose PSIS LOIO estimate had Pareto k̂ 0.74. It uses the same priors, sampler settings and seed as `beetles_fit` (4 chains × 2,000 draws, seed 42). It had 0 divergences and max R-hat 1.003. It was made by `notebooks/beetle_light_pollution/checks/exact_loio.py` in jgraving/unwrap.

## `fit_cache/beetles_loio_{light,pooled,additive,baseline}.csv` — beetle LOIO tables

Each beetle's leave-one-individual-out ELPD and Pareto k̂ under the four beetle models, for the comparison panel of the beetle figure, written by `notebooks/beetle_light_pollution/checks/exact_loio.py` in jgraving/unwrap. The scores are from PSIS, except those of beetles with k̂ above 0.7, which come from a refit without that beetle (`method` is `exact_refit`, and `pareto_k` keeps the PSIS value). `beetles_loio_summary.json` has the comparison before and after the refits, with their convergence checks.

- `beetles_loio_refit_pooled_without_3.nc`: the model that pools directions in both conditions, without beetle 3 (k̂ 0.83). 0 divergences, max R-hat 1.0013, min bulk ESS 1,592, min tail ESS 1,512.
- `beetles_loio_refit_baseline_without_6.nc`: the model without light terms, without beetle 6 (k̂ 0.78). 0 divergences, max R-hat 1.0011, min bulk ESS 3,002, min tail ESS 3,844.

Both use the priors, sampler settings and seed of the full fits (4 chains × 2,000 draws, tune 2,000, target_accept 0.9, seed 42). The earlier tables, from PSIS alone and with k̂ computed as if the draws were independent, are in the history at 51d090c3. There beetle 7 of the additive model had k̂ 0.74. It is now 0.58, so that score is from PSIS again and the refit above is no longer used.

## `fit_cache/bats_{vm,vmu}_ad_v1` — bat fits on the average direction to the lake

The bat von Mises and vMU models with the lake's direction taken as the average direction to the whole lake (the circular mean of the directions to a 20 m grid of points inside it), a sensitivity analysis next to the harmonic field (`bats_vm_h2`, `bats_vmu_h2`) and the smoothed distance (`bats_vm_sd_v1`, `bats_vmu_sd_v1`). Same priors, sampler settings and seed as the harmonic fits, 13,579 steps. vM: 0 divergences, R-hat 1.009, bulk ESS 807. vMU: 0 divergences, R-hat 1.003, bulk ESS 2,403, tail ESS 1,618. They were fitted with `notebooks/bat_homing/fit.py --field average_direction --model vm vmu` in jgraving/unwrap and are compared in `notebooks/bat_homing/checks/lake_reference.py` (jgraving/unwrap#592).

## `fit_cache/bats_vmu_h2_{pooled,null}` — bat treatment codings for LOIO

Two refits of the bat vMU (`bats_vmu_h2`) that differ only in their treatment terms, for the LOIO comparison of treatment codings:

- `bats_vmu_h2_pooled.nc`: one eye-cover indicator (Eye cover, + Magnet and + Anosmia against Control) in place of the three group contrasts in `mu`, `kappa` and the directed weight.
- `bats_vmu_h2_null.nc`: no treatment terms.

They use the same priors, sampler settings and seed as `bats_vmu_h2` (4 chains, tune 2000, draws 4000, target_accept 0.9, seed 123). They were fitted with `notebooks/bat_homing/checks/treatment_loio/fit.py` in jgraving/unwrap. Gates (`*.gate.json`): pooled R-hat 1.005, bulk ESS 964, tail ESS 1628, 0 divergences; null R-hat 1.004, bulk ESS 1065, tail ESS 1917, 0 divergences. The between-bat concentration of directions has a LogNormal(log 30, 0.5) prior.

## `fit_cache/hac_locust_density_own_direction_*_integrated_every*` — the full locust density–order model on thinned steps

`own_direction_model(df, rhs, integrate=True)` of jgraving/unwrap (each locust's mean direction integrated out), refitted by `notebooks/correlated_steps/fit.py` with 4 chains, 2,000 tuning steps, 1,000 draws and seed 123. All seven pass the gates with 0 divergences.

The `every2` table has 9,621 steps, `every2_other` 9,394 and `every3` 6,483.

`every2` keeps every second step starting from the first, `every2_other` the other half, and `every3` every third step.

## `fit_cache/locust_density_own_direction_t_densityxt_order_integrated_log_*` — log link in the full locust model

The integrated density × order model on all steps with a log link instead of softplus: on both concentrations with matched (`log_matched`) or wide (`log_wide`) priors, on the headings' concentration only (`log_kappa_only`), or on the agreement between locusts only (`log_kmu_only`). The links and priors are in each `.meta.json`. They were fitted by `notebooks/locust_marching/own_direction_link.py`, which has since been replaced by `checks/link.py` and the fits in `checks/link/`. Same sampler settings and seed. All four pass the gates with 0 divergences (max R-hat 1.007, min bulk ESS 963, min tail ESS 1,125). They are a comparison and not used by the study.

## How to cite

See [`CITATION.bib`](CITATION.bib). Also cite the study and data deposit of each dataset a fit uses (<https://circularstats.org/unwrap/datasets/>).

## License

See `LICENSE` (copied from the archive).
