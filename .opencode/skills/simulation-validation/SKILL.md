---
name: Simulation Validation
description: Check continuous-variable geostatistical realizations before use: data reproduction, visual artifacts, cross-validation in estimation and probabilistic mode, cumulative histogram and variogram reproduction for every realization, swath plots, ensemble mean versus kriging, upscaling and block-support validation, reconciliation, and correction methods.
---

# Simulation Validation

Simulation is not robust. Realizations must be checked carefully before they are used for resource or uncertainty assessment. Problems commonly come from:

- departures from strict stationarity, including gradational changes and overlapping geological controls;
- implementation decisions such as search, variogram, grid and conditioning;
- inconsistencies between the conditioning data and the implicit multivariate distribution of the method.

Knowing how the algorithm works does not remove the need to check the output. A simulation is not complete until a minimum set of acceptance criteria is met (Leuangthong, McLennan and Deutsch, 2004).

## Minimum acceptance checklist

1. Data are reproduced and the realizations have no visual artefacts.
2. Cross-validation of the conditional mean is reasonable, and the distributions of uncertainty are accurate and as precise as possible.
3. Histogram and variogram are reasonably reproduced for every realization within their uncertainty.
4. Swath plots in the principal directions show that gradational trends are reproduced.
5. The average of many realizations matches a kriged model built with a reasonable, not artificially restricted, search.
6. Resources from the realizations reconcile with production and the differences from legacy models are understood.
7. The checks are repeated at SMU support after upscaling, and the cut-off is applied there.

## Data reproduction and visualization

### Visual inspection

Visual inspection is not definitive, but it is still necessary. Large-scale geological features appear small on a screen, block colouring is distracting, and 3-D variations are hard to judge. Careful inspection can still reveal:

- numerical artefacts and edge effects;
- high grades in known low-grade areas (and vice versa);
- unrealistic continuity or unrealistic randomness;
- discontinuities at domain boundaries or grid edges.

Use a consistent, modern colour scheme across realizations and comparisons. Avoid legacy rainbow defaults. The pattern of variability away from the drillholes should look like the pattern of variability at the drillholes.

### Data reproduction

Gridded simulation assigns simulated values to nodes, so a data value may not be reproduced exactly if two data are closer to the same node. This is a grid-resolution issue, not necessarily a model error.

Extract the simulated values at the data locations and plot them against the data values. Look for:

- systematic offsets or a slope different from one;
- data that are not honoured at all;
- a few large mismatches caused by close data competing for one node.

A small number of mismatches may be acceptable; a systematic failure is not.

## Cross-validation

Cross-validation does not directly check a realization, but it tests many of the simulation parameters. Leave-one-hole-out cross-validation is practical in most cases; k-fold validation is more complete but harder to implement, and interpretive steps such as variogram modelling tend to be unchanged.

Check two modes:

### Estimation mode

- The mean of the estimates should be similar to the mean of the true values.
- The mean squared error should be low.
- The slope of regression of true on estimated should be close to one.
- Points that are significantly over- or under-estimated should be investigated.

### Probabilistic mode

- An accuracy plot (predicted probability versus observed proportion) should lie close to the 45° line.
- The average variance is a measure of precision: lower average variance means sharper, more precise distributions.
- With few drillholes, some departure from the 45° line is acceptable; with many, it is not.

Cross-validation is a check of the parameters and the uncertainty model, not a substitute for checking the realizations themselves.

## Reproduction of statistical parameters

The realizations should reproduce:

- the declustered histogram and mean;
- the variogram, including anisotropy and nugget;
- correlations to secondary variables;
- correlations between simulated variables in multivariate work;
- categorical proportions, if categories are simulated.

The checks below apply to every realization, not only the ensemble average. Plots are the primary evidence; summary statistics alone can hide one bad realization.

### Histograms: cumulative plots of every realization

Plot the **cumulative histogram** (empirical CDF) of the declustered data and of **every** realization on the same axes. The cumulative form is the primary check: it makes differences in the tails, around the cut-off and in the central part of the distribution easier to see than a bar histogram.

- Plot all realizations, not one representative realization, a selected subset or the ensemble average.
- With many realizations, use small multiples, thin overlays with transparency, or a spaghetti plot with the data CDF in a bold colour.
- Check P10, P50, P90, the cut-off region and the extreme tails, not only the mean.
- Compare against the declustered distribution, not the raw clustered histogram.
- A single realization that departs materially is a warning even when the ensemble average looks correct.
- A conventional histogram can be added as a secondary plot, but it does not replace the cumulative check.
- A running CDF as realizations accumulate is useful for convergence, but it is not a substitute for plotting each realization.

### Variograms: experimental variogram of every realization

Plot the experimental variogram of **every** realization, not only one realization or the ensemble average.

- Show all realization variograms, the experimental variogram of the data and the fitted model on the same axes.
- Do this for the omnidirectional variogram and for each principal direction.
- Use the variogram at the support being validated: simulation support first, and the regularised block variogram after upscaling.
- Check nugget, sill, range and anisotropy, not only the fit at one lag.
- The spread of the realization variograms shows the ergodic envelope. A few curves outside it may be acceptable; a systematic departure of all curves is not.
- With 100 realizations, overlay thin lines and keep the data and model bold; do not replace the plot with a single "typical" realization.

### Number of realizations

Aim for **100** realizations. This is enough to stabilise the mean, variance, quantiles and grade–tonnage curves in most studies.

If runtime or storage makes 100 impractical, reduce to **50**, **30** or **20**, in that order, and document why.

| Number | Typical use |
| --- | --- |
| 100 | Default; stable tails, quantiles and grade–tonnage |
| 50 | Large grids or screening; check tail stability |
| 30 | Early-stage or broad uncertainty; coarser tails |
| 20 | Practical minimum; Monte Carlo noise is significant |

Fewer than 20 is not recommended. Whatever number is generated, plot and check all of them.

### Practical notes

- Declustering may need to be adjusted to reproduce the mean closely.
- The variograms of the realizations are often closer to the experimental points than the fitted model, because conditioning pulls them toward the data.
- Parameter uncertainty should be checked at every step. The final histogram and variogram should be compared with the base-case reference results.
- The simulation updates input parameter uncertainty by conditioning to data and clipping to domain boundaries.

## Swath plots

Swath plots check gradational trends and data reproduction in the principal directions.

- Define the three principal directions by azimuth and dip.
- Swaths are slabs perpendicular to each direction, with a distance tolerance.
- Compare the average of the data in each swath with the average of the realizations.

Look for systematic departures: a persistent offset, a trend that the realizations miss, or local swings that are not supported by the data. Departures in sparsely sampled regions may be unavoidable; compare with kriging to see whether the kriging has the same behaviour.

## Ensemble average versus kriging

The average over many realizations at each location should match a kriged (or cokriged) estimate at the same location using reasonable parameters.

Checks:

- visualize the kriged model and the ensemble average side by side;
- cross-plot the ensemble average against the kriged model;
- the correlation should be greater than about 0.97;
- the difference in the means should be small — less than about 1% is preferred; 1.5% is marginal and needs an explanation.

Use a kriging search that is large enough to be conditionally unbiased, not artificially restricted. A difference may be explained by declustering; if not, reconsider the declustering or the simulation parameters.

## Validation at the reporting support

Every check above is made at simulation support. If the model is reported at SMU or block support, repeat the checks after upscaling. The two levels answer different questions, and one does not replace the other.

| Check | Simulation support | SMU support |
| --- | --- | --- |
| Data honouring | Required | Not expected |
| Histogram | Target at simulation support | Block histogram after averaging |
| Variogram | Simulation-support model | Regularised block variogram |
| E-type versus kriging | Point kriging | Block kriging with block covariance |
| Variance | Point variance | Reduced block variance |
| Swath plots | Point scale | Block scale |
| Grade–tonnage | Not meaningful | Required |
| Tonnes and metal | Check | Reconcile |

### Upscaling checks

- Average each realization in original units, volume- or mass-weighted.
- Confirm that an integer number of simulation nodes fills each SMU.
- Compare the block histogram with the expected change-of-support distribution, not the point histogram.
- Check that block variance is lower than point variance, and that the reduction is consistent with the block size and variogram.
- Compare the block E-type with block kriging using block covariances and a reasonable search.
- Recompute grade–tonnage and confirm that tonnes and metal reconcile with the fine model.
- Inspect partial blocks at topography, contacts and property boundaries.

### Direct block simulation

If the realizations were generated directly at block support, validate the block histogram, block variogram and block conditioning. Do not expect point data to be honoured, and do not use the result to claim point-scale selectivity.

### Cut-off support

Apply the cut-off at the SMU, then aggregate to the reporting block. Applying a cut-off to a larger block mixes selectivity scales and biases the grade–tonnage curve.

## Other checks

- Compare with previous or legacy models and explain the differences.
- Reconcile with production sampling and process measurements where available.
- Separate the effects of new data and new parameters: run the new parameters on the old data, then the old parameters on the new data.
- Check that the realizations provide a reasonable model of uncertainty for the intended decisions.

## Correction

Fix errors and mistakes first. Modern simulation software is unlikely to be wrong, but parameters can be set or entered incorrectly, data can be wrong, and domains can be inconsistent.

### Diagnostic runs

When tracking down a problem:

1. **Run unconditional realizations.** The data cannot interfere with the result.
2. **Run with a pure nugget variogram.** The variogram cannot interfere with the result.
3. **Run the full grid without clipping to domain boundaries.** This removes issues caused by non-stationarity and clipping.

These runs isolate whether the problem is in the data, the variogram, the domains or the simulation parameters.

### Ratio correction to kriging

If the realizations are globally acceptable but locally biased — for example, they do not follow the local data closely enough — correct each location so that the ensemble mean matches kriging:

```
ẑ(u;l) = z(u;l) · z_OK(u) / [ (1/L) Σ_k z(u;k) ]
```

where `z_OK` is an ordinary kriged estimate with a reasonable search (often 20–50 data), and `L` is the number of realizations.

Properties:

- requires a nonzero ensemble mean;
- does not introduce negative values if the original values and the kriged estimate are nonnegative;
- multiplies the local variance by the square of the correction factor;
- artefacts in the kriging (from a restricted search) will appear in the realizations, and the uncertainty will be influenced by the correction.

### Quantile-to-quantile correction

To force the realizations to match a representative distribution:

```
ẑ1(u;l) = F_rep⁻¹( F_L( z(u;l) ) )
```

where `F_rep` is the representative distribution and `F_L` is the distribution of the realizations.

The problem is that this can change the data values. A progressive correction avoids that.

### Progressive quantile correction

Apply the quantile correction gradually, with no change where the kriging variance is zero and a larger change far from the data:

```
ẑ(u;l) = z(u;l) + [ ẑ1(u;l) − z(u;l) ] · σ_OK²(u) / σ_max²
```

where `σ_OK²` is the ordinary kriging variance and `σ_max²` is the variogram sill.

The progressive correction may need to be applied several times to achieve histogram reproduction. One reasonable approach is to fix the distribution of all realizations together while allowing each realization to fluctuate.

### When to correct

Corrections should be considered only when there are significant problems, for example:

- a global difference of about 3% or more in mean grade;
- local changes that are clearly evident on swath plots;
- a systematic failure to reproduce the histogram or variogram.

Corrections must be documented, the corrected realizations must be checked again, and the effect on uncertainty must be understood. Do not use correction to hide a modelling error.

## Workflow

1. **Check data reproduction** and inspect the realizations visually.
2. **Cross-validate** the simulation parameters in estimation and probabilistic mode.
3. **Plot the cumulative histogram and the experimental variogram of every realization** against the declustered data, the fitted model and the experimental variogram of the data.
4. **Produce swath plots** in the principal directions.
5. **Compare the ensemble average with kriging**; compute the correlation and mean difference.
6. **Upscale** the realizations to SMU support and repeat the checks at block support.
7. **Reconcile** with production and compare with legacy models.
8. **Investigate** any failure with unconditional, pure-nugget and unclipped diagnostic runs.
9. **Correct only if necessary**, using a documented method; then re-run the checks.
10. **Document** the checks, corrections and remaining uncertainty.

## QC checklist

- [ ] Realizations reproduce the data at data locations, allowing for grid resolution.
- [ ] Visual inspection shows no artefacts, edge effects or implausible continuity.
- [ ] Cross-validation in estimation mode shows low bias and a slope near one.
- [ ] Accuracy plots lie close to the 45° line; average variance is acceptable.
- [ ] Cumulative histograms of all realizations are plotted against the declustered data.
- [ ] Experimental variograms of all realizations are plotted against the data and the model.
- [ ] The target is 100 realizations, or a documented reduction to 50/30/20 with convergence checks.
- [ ] Declustered histogram and mean are reproduced.
- [ ] Variogram and anisotropy are reproduced within ergodic fluctuations.
- [ ] Correlations to secondary variables or other simulated variables are reproduced.
- [ ] Swath plots in three principal directions show no unexplained bias.
- [ ] Ensemble mean matches kriging with correlation >0.97 and mean difference <1–1.5%.
- [ ] Validation is performed at simulation support and, after upscaling, at SMU support.
- [ ] Block histogram and variance reduction are consistent with change of support.
- [ ] Block E-type matches block kriging with block covariance.
- [ ] Cut-off and grade–tonnage are evaluated at SMU support.
- [ ] Resources reconcile with production; legacy differences are explained.
- [ ] Any correction is documented, justified and re-checked.
- [ ] Uncertainty after correction is still meaningful.

## Red flags and stop conditions

Do not accept the realizations when:

- data are systematically not reproduced;
- visual artefacts or edge effects are obvious;
- cross-validation shows strong conditional bias or poor uncertainty;
- histograms or variograms are checked for only one realization or only the ensemble average;
- the cumulative histogram of every realization is not inspected;
- the experimental variogram of every realization is not inspected;
- the number of realizations is reduced without checking convergence;
- swath plots show persistent unexplained trends;
- the ensemble mean differs from a reasonable kriging by more than about 1.5% without explanation;
- validation stops at simulation support and the SMU model is never checked;
- block variance equals point variance, suggesting no change of support;
- the upscaled histogram matches the point histogram exactly;
- the cut-off is applied at the reporting block rather than the SMU;
- resources do not reconcile and the difference is unexplained;
- corrections are being used to mask a data, domain or parameter error;
- only one realization is inspected;
- the simulation has not been checked at all.

## Reporting

Record:

- domains, variables, support ladder and grid;
- simulation method and parameters;
- data reproduction statistics;
- cross-validation results in estimation and probabilistic mode;
- histogram and variogram reproduction for every realization;
- number of realizations and the reason for any reduction;
- swath plots and interpretation;
- ensemble-average versus kriging comparison;
- upscaling method, averaging weights and block-support validation;
- reconciliation and legacy-model comparison;
- any corrections applied, with justification and re-check results;
- remaining uncertainty and limitations;
- software, date and author.

## Related skills

The realizations being checked come from **Conditional Simulation**. The kriging comparison uses **Kriging**; the transform and variogram are covered by **Gaussian Transformation** and **Variography**; domains and declustering by **Stationarity** and **Declustering**. Categorical realizations are checked in **Truncated Gaussian Simulation**. SIS realizations are covered by **Sequential Indicator Simulation**.

## Reference

Deutsch, C.V. (2017). Checking Continuous Variable Realizations – Mining. In J.L. Deutsch (Ed.), *Geostatistics Lessons*. https://geostatisticslessons.com/lessons/checkingmin

The lesson is an educational resource. The minimum acceptance criteria are from Leuangthong, O., McLennan, J.A. and Deutsch, C.V. (2004). Minimum acceptance criteria for geostatistical realizations. *Natural Resources Research*, 13(3), 131–141.
