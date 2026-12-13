---
name: Gaussian Transformation
description: Transform earth science variables to a Gaussian distribution for geostatistics; build source distributions with mandatory declustering weights, despike ties and detection limits, apply quantile-to-quantile normal scores, extrapolate tails, back-transform results and validate the workflow.
---

# Gaussian (Normal Score) Transformation

Many geostatistical algorithms — simple kriging, multi-Gaussian kriging, sequential Gaussian simulation, truncated and pluriGaussian simulation — assume a multivariate Gaussian distribution. Earth science variables are almost never Gaussian. The standard workflow is:

1. transform the data to a univariate standard normal distribution;
2. run the Gaussian-based algorithm in transformed units;
3. back-transform the results to original units.

The transformation is simple in principle and full of implementation traps. Errors in the source distribution, spikes, tails or back-transformation propagate directly into the estimate or simulation.

## Why use the Gaussian distribution

The multivariate Gaussian is fully parameterised by a mean vector and a variance–covariance matrix:

```
f_Y(y) = 1/sqrt((2π)^n |Σ|) · exp[−½ (y−μ)ᵀ Σ⁻¹ (y−μ)]
```

Its key property for geostatistics is that **all conditional distributions are Gaussian** and are parameterised by a mean and variance obtained from the normal or simple cokriging equations. There is no practical alternative for computing conditional distributions and simulating continuous properties.

The price is the requirement that the univariate distribution be Gaussian. The transform supplies that.

## Quantile-to-quantile normal score transform

Match the `p`-quantile of the data distribution to the `p`-quantile of the standard normal distribution:

```
y = G⁻¹(F_Z(z))        for every z
```

where `F_Z` is the cumulative distribution of the data, `G⁻¹` is the inverse standard normal CDF, and `y` is the normal score.

In practice, with sorted data `z_1 < z_2 < … < z_n` and normalized weights `w_i`:

```
cp_i = Σ_{j=1}^{i} w_j
p_i  = (cp_i + cp_{i−1}) / 2,     cp_0 = 0
y_i  = G⁻¹(p_i)
```

Averaging with the value below avoids the systematic bias caused by the “less than or equal to” definition of the CDF. The result is a monotonic mapping: ranks are preserved, but the spacing between values changes.

Graphical check: on the porosity example, a value of 10.0 maps to a normal score of about −0.45 by reading its cumulative frequency on the data CDF and the same frequency on the standard normal CDF.

The GSLIB program `nscore` implements this. Other software uses the same principle with different plotting-position conventions; confirm the convention before comparing transformed values.

## Representative source distribution

The transform is only as good as `F_Z`. Build a representative distribution **for each variable within each stationary domain**. If a trend was removed, the distribution is the distribution of the residuals.

**Declustering weights are mandatory in the transformation.** The source distribution must be weighted by the spatial representativity of each datum. An unweighted transform is not an acceptable default: it biases every quantile, the normal scores, the variogram, the estimate or simulation, and the back-transformed resources.

Compute the weights per variable and per domain from the sample locations, before despiking and transformation. Do not weight the transformed values or derive weights from the Gaussian scores.

Requirements:

- **Declustering weights are mandatory.** Clustered sampling over-represents some areas. The source distribution is a non-parametric list of sorted values with normalized declustering weights. Omitting the weights biases the transformation and every downstream result. Equal weights are acceptable only when sampling is demonstrated to be uniform; record the check that justified them. See **Declustering**.
- **Carry the weights through the sort.** The weights, not the raw counts, define the cumulative probabilities.
- **Do not pool across domains.** Different populations produce a mixed, artificial CDF and a distorted transform.
- **Do not use the raw histogram blindly.** Bias, missing ranges, truncation at detection limits and spikes all propagate.
- **Consider multiple realizations of the source distribution.** Modern workflows can use several plausible distributions from spatial bootstrap, expert scenarios or alternative declustering; this integrates uncertainty into the transform.

If the distribution is smoothed or fitted, the data values are replaced by values representing the fitted distribution before the transform.

## Despiking

A **spike** is a set of identical values. Spikes commonly occur at:

- analytical detection limits (minimum or maximum);
- zeros or below-detection values;
- rounded or capped assays;
- repeated measurements.

The Gaussian distribution has no spikes, so ties must be ordered before transformation. This is called **despiking**.

Methods and trade-offs:

| Method | Effect |
| --- | --- |
| **Random tie-breaking** | Removes the spike but introduces artificial variability |
| **Moving-average ordering** | Orders tied values by a local average; avoids randomness but introduces artificial continuity (Verly, 1984) |
| **Blended approach** | Partly moving average, partly random; increasingly used |
| **Separate the spike population** | Best when the spike is a distinct population (for example zeros below detection) |

Guidance:

- Isolate a zero/below-detection spike as a separate population where possible, rather than mixing it into the main distribution.
- Random despiking may be acceptable when the spike is a very small percentage of the data.
- Ordering by a moving average can create spurious spatial structure; use it with care and check the variogram.
- Record the method and its parameters; despiking choices change the transformed values and the variogram.

## Tails and back-transformation

The reverse transform is:

```
z = F_Z⁻¹(G(y))
```

The back transform is sensitive to the tails. The sample minimum and maximum are unlikely to be the true minimum and maximum of the property over the entire domain. If the tails are not extended:

- the most extreme normal scores are compressed back to the sample min/max;
- high and low values are under-represented;
- grade–tonnage and risk results are distorted.

Practice:

- Choose reasonable minimum and maximum tail values, supported by geology, analogous deposits or the physics of the variable.
- Use a simple extrapolation function beyond the data range: linear is simplest; hyperbolic and power models are also used (GSLIB). Document the choice.
- Do not extrapolate far beyond what the data and geology can support.
- Check the back-transformed distribution against the original data.

## Gaussian-space modelling

- **Transform before variogram analysis.** The variogram required by Gaussian kriging or simulation is the variogram of the normal scores, not of the original variable.
- The transform reduces the influence of outliers and smooths irregularities, so the normal-score variogram is often better behaved than the raw variogram.
- **Do not transfer a variogram fitted in Gaussian space back to original units.** Fit and use the model in the space where the algorithm operates.
- Kriging and simulation produce results in Gaussian units; back-transform the full conditional distribution or each realization, not just a mean.

## The nonlinear back-transform trap

The inverse transform is nonlinear, so:

```
E[Z] ≠ F_Z⁻¹(G(E[Y]))
```

You cannot back-transform a kriged mean, a mean normal score, or an average of realisations as if it were a quantile. That produces a biased estimate of the mean.

Correct approaches:

- back-transform each realisation or each quantile of the conditional distribution, then average;
- use the full conditional distribution from multi-Gaussian kriging or simulation;
- apply a documented bias correction if a single back-transformed value is required;
- validate the back-transformed mean against the declustered data mean.

This is one of the most common and most consequential mistakes in Gaussian workflows.

## Multivariate considerations

A univariate normal score transform for each variable does **not** guarantee a multivariate Gaussian distribution. For multivariate Gaussian simulation or cokriging:

- check bivariate normality (scatterplots, bivariate QQ plots, correlation of normal scores);
- model the joint distribution with the linear model of coregionalization in Gaussian space;
- use a stepwise conditional transform when variables have complex dependence;
- consider Hermite polynomial fits where required, for example in change of support or disjunctive kriging.

For truncated and pluriGaussian methods, the transform applies to latent Gaussian variables; the truncation rules, data coding and categorical-to-continuous mapping need separate care. Transforming categorical variables to continuous values must respect spatial correlation and is non-unique.

## Workflow

1. **Define the stationary domain and the support.** Transform per variable and per domain; do not mix populations or supports.
2. **Build the representative distribution.** Sort the data, attach **mandatory normalized declustering weights**, and compute cumulative probabilities with the midpoint convention.
3. **Remove or model trends first** if the domain is non-stationary; transform the residuals and retain the trend for later addition.
4. **Despike.** Identify detection limits, zeros and repeated values; choose and record a despiking method; isolate distinct spike populations where possible.
5. **Apply the transform** `y = G⁻¹(p)`. Check that the mapping is monotonic and covers every datum.
6. **Validate the normal scores.** Histogram and QQ plot against N(0,1), mean near 0, variance near 1. Small deviations are expected from plotting-position choices; large ones indicate a distribution or weighting problem.
7. **Compute the variogram in Gaussian space** and fit a permissible model. See **Variography**.
8. **Run the Gaussian algorithm** (kriging, simulation, truncated/pluriGaussian).
9. **Back-transform** each realisation or conditional distribution, with documented tail extrapolation.
10. **Validate the result** against the declustered data: mean, variance, histogram, grade–tonnage, spatial trends and cross-validation.

## QC checklist

- [ ] The transform is applied per variable and per stationary domain.
- [ ] **Declustering weights are mandatory and were used**; equal weights are documented as justified by uniform sampling.
- [ ] Cumulative probabilities use the midpoint convention and normalized weights.
- [ ] Trends were removed or modelled before transforming.
- [ ] Spikes and detection limits were identified and despiked with a recorded method.
- [ ] Distinct zero/below-detection populations were separated where possible.
- [ ] The transformed distribution is close to N(0,1) by histogram and QQ plot.
- [ ] The variogram was computed on the normal scores, not the raw values.
- [ ] Tail minimum and maximum and the extrapolation function are documented.
- [ ] The back transform is applied to realisations or quantiles, not to a mean.
- [ ] Back-transformed mean and variance reproduce the declustered data.
- [ ] Multivariate Gaussian assumptions were checked when multiple variables are used.
- [ ] Categorical/latent-variable transforms were handled separately.
- [ ] Software, plotting-position convention and parameters are recorded.

## Red flags and stop conditions

Revisit the transform when:

- the raw (non-declustered) histogram was used;
- declustering weights were omitted, or raw counts were used instead of weights;
- equal weights were assumed without checking that sampling is uniform;
- data from different domains or populations were pooled;
- a large spike or detection-limit population was transformed without despiking;
- despiking introduced obvious artificial continuity or variability;
- the normal scores have a mean far from 0 or variance far from 1;
- the normal-score variogram is noisy or inconsistent with the transformed histogram;
- the tails were truncated at the sample min/max;
- a kriged mean or average realisation was back-transformed directly;
- the back-transformed mean does not match the declustered data mean;
- multiple variables were assumed multivariate Gaussian without checking;
- categorical variables were transformed as if continuous without justification;
- the transform parameters cannot be reproduced.

## Reporting

Record:

- domain, variable and support;
- source distribution and **mandatory declustering method and weights** (or the documented justification for equal weights);
- trend treatment;
- despiking method and parameters, including detection-limit handling;
- plotting-position or cumulative-probability convention;
- transform software and version;
- normal-score validation statistics and plots;
- tail minimum/maximum and extrapolation model;
- back-transformation method and validation;
- multivariate checks, if applicable.

## Related skills

The source distribution depends on **Declustering** and **Stationarity**. The variogram is fitted in Gaussian space using **Variography**, and Gaussian kriging/simulation is covered by **Kriging**. Gaussian simulation algorithms are covered by **Conditional Simulation**. MGK uses the transform directly for local distributions; see **Multigaussian Kriging**. Linear decorrelation alternatives are covered by **PCA and MAF**. For a multivariate Gaussian transform that removes complex dependence, see **PPMT**. GMM-SCT detrending is covered by **Detrending**. Truncated Gaussian methods use Gaussian latent variables; see **Truncated Gaussian Simulation**. Heterotopic data can be completed with **Multivariate Data Imputation** before Gaussian modelling. Compositional variables need a log-ratio transform first; see **Compositional Data**. The full sequence of transforms and back-transforms in a resource study is covered by **Resource Estimation Workflows**.

## Reference

Pyrcz, M.J. and Deutsch, C.V. (2018). Transforming Data to a Gaussian Distribution. In J.L. Deutsch (Ed.), *Geostatistics Lessons*. https://geostatisticslessons.com/lessons/normalscore

The lesson is an educational resource, not a peer-reviewed journal article. It builds on GSLIB `nscore` (Deutsch and Journel, 1998) and Verly (1984) for despiking.
