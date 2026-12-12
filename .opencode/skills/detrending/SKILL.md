---
name: Detrending
description: Model and remove large-scale trends for geostatistics; build smooth trend models with kriging or moving windows, detrend residuals, choose traditional or GMM-SCT workflows, validate trend-residual independence, and add the trend back.
---

# Detrending and Trend Modeling

A trend is a large-scale prevailing tendency in a geological variable — a fining-upward sequence, a grade decrease away from an intrusion, or a regional geochemical gradient. In geostatistics the variable is decomposed into a smooth deterministic trend and a stochastic residual:

```
Z(u) = m(u) + R(u)
E[R(u)] = 0
E[Z(u)] = m(u)
```

The trend violates the assumption of a location-independent mean. Detrending removes the large-scale component so that the residuals can be treated as stationary for variography, kriging or simulation. The trend is added back afterwards.

## Stationarity context

A random function is first-order stationary when `E{Z(u)} = m` is constant, and second-order stationary when the covariance depends only on the lag vector. A trend makes the mean location-dependent, so the first-order assumption fails.

The decision of stationarity groups geologically similar data so that population statistics can be inferred. A trend is a systematic departure from that pooling assumption; it should be modelled explicitly, not hidden in a variogram.

Trends can be detected from:

- geological understanding and process models;
- contour maps or location plots of the data;
- moving-window averages;
- experimental variograms that rise above the sill;
- directional variograms whose behaviour changes systematically with direction.

A variogram rising above the total variance is a strong signal of a trend.

## Trend modeling

The goal is to model the smooth large-scale deterministic component. Trend models are built from data and involve subjective choices. Neither over-fitting nor under-fitting is acceptable.

### Balance of variability

- **Over-fitting** puts too much variability in the trend and leaves residuals with too little variability, so the final model under-states uncertainty and may show artificial destructuring.
- **Under-fitting** leaves a trend in the residuals and fails to reproduce the observed geological pattern.
- McLennan (2007) suggests the trend should account for no more than about **50% of the data variability**, though this is subjective.
- There is no objective measure of trend "goodness". Use visual texture, cross-validation, residual variograms and geological judgement.

A basic rationality check: the mean of the trend model should equal the declustered mean of the data, which is equivalent to the mean of the residuals being zero.

### Kriging the trend

Kriging is a practical way to build a smooth trend:

- use a **large search or global kriging** if the number of data permits;
- use **block kriging** so the trend does not reproduce the data exactly;
- model the trend variogram **separately** from the underlying variable's variogram;
- give the trend variogram a **large nugget (about 30–40%)**; the range controls how quickly the trend reverts to the global mean away from the data;
- beware of search artefacts from a restricted search; a smooth map requires a wide or global neighbourhood.

### Moving-window averages

A window is centred on each location and the weighted average of the samples inside it is assigned:

```
m*(u) = Σ_i w_i · z(u_i) / Σ_i w_i
```

Weights must be nonnegative and sum to a positive value. Equal weights give an arithmetic average; distance or Gaussian-like weights give a smooth result without discontinuities. Unlike kriging, a moving average cannot produce negative weights or values outside the data range.

Key choices:

- **Window size** controls the variability of the trend. A small window reproduces data and maximizes variability; a large window under-fits.
- **Window anisotropy** should be less than the data anisotropy. A useful starting point is the square root of the anisotropy ratio:

```
A_trend ≈ sqrt(a_hmax / a_hmin)
```

- **Number of composites** also controls smoothness. A common practical minimum is **100–200 composites**, except for very sparse or 2-D data.
- One selection approach is to choose the number of composites that minimizes the correlation between the trend and the residuals, then multiply by a smoothing factor of about **1.8–2.0** (Qu, 2018).

These are starting points, not rules. The visual texture, cross-validation and residual variogram should guide the final choice.

## Traditional detrending workflow

1. Model the exhaustive trend `m*(u)` over the domain.
2. Compute residuals at the data: `r(u_i) = z(u_i) − m*(u_i)`.
3. Compute and model the variogram of the residuals.
4. Estimate or simulate the residuals.
5. Add the trend back: `z*(u) = m*(u) + r*(u)`.

This works well when:

- the trend does not explain a large proportion of the variance;
- the residuals and the collocated trend are nearly independent.

### The non-negativity problem

For a strictly non-negative variable, the additive decomposition imposes a constraint. To keep `Z` non-negative after adding the trend back, simulated residuals must satisfy:

```
r*(u) ≥ −m*(u)
```

Standard unconstrained simulation does not enforce this. Adding an unconstrained residual field to the trend can produce negative grades. The constraint must be handled explicitly, for example by truncation, constrained simulation, or the modern transformation approach.

## Modern approach: GMM-based stepwise conditional transform

The modern approach performs a stepwise conditional transform (SCT) of the data conditional to the collocated trend, using a Gaussian mixture model (GMM) to represent the bivariate data–trend relationship. It targets probabilistic modelling and avoids the non-negativity problem.

Workflow:

1. Determine the representative distribution `F_Z(z)`.
2. Normal score the data with declustering weights: `y_z = G⁻¹(F_Z(z))`.
3. Model the exhaustive trend of the normal scores `y_m*(u)`.
4. Normal score the trend model: `y_m = G⁻¹(F_ym*(y_m*(u)))`.
5. Fit a GMM to the collocated `(y_z, y_m)` values using declustering weights.
6. Apply the SCT conditional to the trend: `y'_z = G⁻¹(F_{Z|m}(y_z | y_m))`.
7. Compute and model the variogram of `y'_z`.
8. Simulate `y'(u)`.
9. Reverse the GMM-SCT, then reverse the normal score transform, to obtain realizations in original units.

Properties:

- transforming both data and trend to standard normal improves GMM fitting;
- the SCT makes the transformed residual independent of the collocated trend at `h = 0`; with a fitted GMM this is approximate and must be checked;
- independence at other lags is not guaranteed;
- back-transformation reproduces the fitted bivariate data–trend relationship;
- no negative values are generated.

Practical GMM settings:

- choose the fewest kernels that capture the bivariate complexity, typically **2–5**;
- inspect the bivariate data–trend scatter and the fitted density contours;
- include declustering weights in the fit;
- check that the GMM marginals are reasonably normal.

## Residual variography after detrending

Check the correlation between the residuals and the collocated trend. It is often near zero, but this need not hold, especially for positively skewed variables. The variogram of the residuals is what simulation or kriging will use. Expect some destructuring of the original variogram because long-range continuity has been moved into the trend, but the destructuring should not be excessive.

Checks:

- the residual variogram should not be pure nugget; a pure nugget suggests the trend was over-fit or that a trend was unnecessary;
- subtracting a smooth additive trend preserves the unstandardized nugget, but the nonlinear GMM-SCT can change its scale, so check the residual nugget;
- the trend is modelled with a muted version of the underlying anisotropy, so the residuals should retain the same major/minor directions with reduced, not inverted, anisotropy;
- fit the residual variogram and compare it with the original variogram; large loss of short-scale structure is a warning.

## Extrapolation

Trend extrapolation beyond the data is unavoidable at domain margins but should be controlled.

- Different algorithms behave differently beyond the data: kriging reverts to the global mean, while a moving average depends on the window.
- One option is to hold the trend constant beyond a distance threshold.
- Synthetic data or a geological constraint may be needed to control extrapolation.
- Do not let the trend extrapolate to physically implausible values.

## Multivariate trends

For multiple variables:

1. normal score each variable independently;
2. model a trend of the normal scores for each variable;
3. apply the SCT conditional to each variable's trend;
4. apply a PPMT step to reach a multivariate Gaussian distribution;
5. reverse all transforms in the correct order.

Each variable has multiple forward and back transforms. Correlations with the trends must be rechecked after a transform that mixes variables; they are not automatically preserved.

## Categorical variables

Trends also occur in categorical variables as spatially varying proportions. Model the trend in the proportions and simulate categorical values conditional to it. The same principles apply: the trend should be smooth, not over-fit, and the residual structure should remain meaningful.

## Workflow

1. Decide whether a trend is present using geology, maps, moving windows and variograms.
2. Decide whether modelling a trend is justified; sparse data and weak geological understanding increase the risk of over-fitting.
3. Choose the trend method: kriging or moving window.
4. Build a smooth trend and check its mean against the declustered data mean.
5. Detrend:
   - traditional residuals `r = z − m*`; or
   - GMM-SCT of normal scores conditional to the normal-score trend.
6. Check trend–residual correlation at `h = 0` and other lags.
7. Model the residual variogram; check destructuring and nugget.
8. Estimate or simulate the residuals.
9. Add the trend back or reverse the GMM-SCT and normal score transforms.
10. Validate histogram, variogram, swath plots and the reproduced trend.
11. Document the method, parameters and checks.

## QC checklist

- [ ] A trend is justified by geology and data, not imposed by default.
- [ ] The trend is smooth and does not reproduce the data.
- [ ] The trend mean matches the declustered data mean.
- [ ] The trend explains a reasonable proportion of the variance (not more than about 50% without justification).
- [ ] The trend–residual correlation is near zero at `h = 0` and checked at other lags.
- [ ] The residual variogram is not pure nugget.
- [ ] Destructuring of the residual variogram is not excessive.
- [ ] The residual nugget and anisotropy are checked after the transform.
- [ ] The non-negativity constraint is handled explicitly.
- [ ] Extrapolation beyond the data is controlled.
- [ ] Histogram, variogram and swath plots reproduce the trend and variability.
- [ ] Multivariate correlations with trends are rechecked after mixing transforms.
- [ ] All parameters and transforms are documented.

## Red flags and stop conditions

Revisit the work when:

- the trend is over-fit and the residuals are nearly pure nugget;
- the trend is under-fit and the variogram still rises above the sill;
- the trend mean does not match the declustered data mean;
- the trend–residual correlation is significant and ignored;
- traditional detrending produces negative values;
- the residual variogram loses almost all short-scale structure;
- the trend extrapolates to implausible values;
- a trend is modelled from sparse data with little geological support;
- multiple trend models were never compared;
- multivariate correlations are assumed preserved after PPMT/SCT;
- the final realizations do not reproduce the trend or the histogram.

## Reporting

Record:

- evidence for the trend (geology, maps, variograms);
- trend method and parameters (search, window, anisotropy, number of composites, smoothing);
- trend mean and proportion of variance explained;
- trend–residual correlation checks;
- detrending method (traditional or GMM-SCT);
- GMM kernels and fitting details;
- residual variogram and destructuring assessment;
- simulation/estimation method for residuals;
- back-transform and validation;
- extrapolation treatment;
- multivariate transforms and correlation checks;
- software, date and author.

## Related skills

Trends are a stationarity decision; see **Stationarity**. The residual variogram is covered by **Variography**, and estimation/simulation by **Kriging** and **Conditional Simulation**. The GMM-SCT workflow builds on **Gaussian Transformation**, and **PPMT** is used for multivariate trends. **Simulation Validation** covers the final checks. Trends in categorical proportions are covered by **Truncated Gaussian Simulation**. SIS with locally varying proportions is covered by **Sequential Indicator Simulation**. Whether detrending belongs in a given study is covered by **Resource Estimation Workflows**.

## References

- Harding, B. and Deutsch, C.V. (2021). Trend Modeling and Modeling with a Trend. In J.L. Deutsch (Ed.), *Geostatistics Lessons*. https://geostatisticslessons.com/lessons/trendmodeling
- Leuangthong, O. and Deutsch, C.V. (2004). Transformation of residuals to avoid artifacts in geostatistical modelling with a trend. *Mathematical Geology*, 36(3), 287–305.
- Qu, J. and Deutsch, C.V. (2018). Geostatistical simulation with a trend using Gaussian mixture models. *Natural Resources Research*, 27(3), 347–363.
- McLennan, J.A. (2007). *The Decision of Stationarity*. PhD thesis, University of Alberta.
- Manchuk, J.G. and Deutsch, C.V. (2011). A short note on trend modeling using moving windows. CCG Annual Report 13, Paper 403.
- Isaaks, E.H. and Srivastava, R.M. (1989). *An Introduction to Applied Geostatistics*. Oxford University Press.
