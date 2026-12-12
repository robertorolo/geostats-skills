---
name: Variography
description: Infer, model and validate variograms and covariances for geostatistics; choose covariance functions and permissible models, build nested structures, find geometric and zonal anisotropy, use robust estimators correctly, and fit the linear model of coregionalization for multivariate estimation.
---

# Variography

Variography quantifies spatial continuity. It produces the model that kriging, simulation, change-of-support methods and sampling decisions all depend on. The experimental variogram is a noisy summary of data pairs; the variogram model is an interpretation constrained by geology and by mathematical validity.

This skill covers:

- covariance, variogram and related continuity functions;
- permissible variogram/covariance models and nested structures;
- geometric and zonal anisotropy and how to find it;
- robust estimators and why they cannot be used directly for kriging;
- the linear model of coregionalization (LMC) for multivariate work.

## Core relationships

For a stationary random function `Z(u)` with mean `m` and finite variance:

```
C(h) = E{Z(u)·Z(u+h)} − m²                  covariance
γ(h) = ½·E{[Z(u+h) − Z(u)]²}                variogram
ρ(h) = C(h)/C(0) = 1 − γ(h)/C(0)            correlogram
C(h) = C(0) − γ(h)                          under second-order stationarity
```

Under the weaker intrinsic hypothesis only increments are stationary:

```
E{Z(u+h) − Z(u)} = 0
Var{Z(u+h) − Z(u)} = 2γ(h)
```

The intrinsic framework does not require a finite point variance or a covariance. This is why variogram-based kriging can work where a covariance model cannot be defined.

Other continuity functions:

| Function | Definition / use |
| --- | --- |
| **Covariance** `C(h)` | Second-order stationary; positive definite |
| **Variogram** `γ(h)` | Intrinsic or second-order; conditionally negative definite |
| **Correlogram** `ρ(h)` | Standardized covariance in [−1, 1] |
| **Madogram** | Mean absolute difference, `½E|Z(u+h) − Z(u)|`; robust but not a variogram |
| **Rodogram** | Mean square root absolute difference; very robust, not a variogram |
| **Pairwise relative variogram** | Standardizes each pair by its mean; handles proportional effect |
| **General relative variogram** | Divides `γ(h)` by the squared lag mean |
| **Non-ergodic correlogram** | Uses lag-specific means and variances; robust to trends/clustering |
| **Indicator variogram** | Variogram of a threshold indicator; used for categorical/probabilistic work |
| **Cross-covariance** `C_ij(h)` | Covariance between variables `i` and `j` at lag `h`; can be asymmetric in `h` |
| **Cross-variogram** `γ_ij(h)` | Half the covariance of the increments of two variables; can be negative; symmetric |
| **Cross-correlogram** `ρ_ij(h)` | Standardized cross-covariance; asymmetric in lag direction |
| **Pseudo-cross-variogram** | Half the mean squared cross-increment; nonnegative, asymmetric; own validity rules |

## Experimental variography

The experimental variogram at lag `h` is the average squared difference over all pairs separated by approximately `h`:

```
γ(h) = 1/(2N(h)) · Σ [z(u_i) − z(u_j)]²
```

Practical decisions:

1. **Lag spacing and tolerance.** Choose a lag close to the shortest reliable data spacing, with a tolerance that keeps enough pairs. An injudicious first lag produces a spurious erratic short-range structure. The optimal lag can be chosen by inspecting the distribution of pair distances and squared differences, not by software default.
2. **Number of pairs.** Always retain and inspect `N(h)`. A point based on only a few pairs is unreliable and should not drive the model.
3. **Directional tolerance.** Use the smallest angle that still yields stable variograms. Large tolerances blend directions and hide anisotropy; small tolerances give too few pairs. Try several and document the choice.
4. **Lag limit.** Do not interpret lags beyond about half the field width in that direction; the number of pairs collapses and the estimate becomes unreliable.
5. **Omnidirectional vs directional.** The omnidirectional variogram is usually better behaved and is a good starting point, but it is not evidence of isotropy. Directional variograms are required to test anisotropy.
6. **Downhole variogram.** Use it to estimate the nugget and short-scale structure, because it uses closely spaced samples along the hole without directional blurring.
7. **Trends.** A trend makes the variogram rise above the sill and can look like very long-range continuity. Remove or model the trend before interpreting the variogram; a power model can fit a trend but has no sill or covariance counterpart.
8. **Outliers.** The squared-difference estimator is sensitive to extreme values. Inspect h-scatterplots, consider capping/separating populations, and use robust estimators for interpretation (not directly for kriging).
9. **Support.** The variogram depends on sample support. Do not mix composite lengths, core diameters or sample types without testing. Regularization lowers the nugget and sill and lengthens the range.
10. **Declustering weights are not used in the variogram.** More pairs occur in densely sampled areas, so short lags reflect clustered data. The sill is still the naive equal-weighted sample variance, understood as a dispersion variance for the finite domain.

## Cross-spatial continuity

Univariate variograms describe each variable in isolation. Multivariate work also needs the **cross** spatial continuity between variables: how a high value of one variable relates to values of another at a separation `h`. These functions are required for cokriging, co-simulation, the LMC and any test of multivariate spatial consistency.

Cross functions are not independent of the direct functions. They must satisfy symmetry, bound and positive-definiteness conditions, and they are usually modelled jointly with the direct variograms.

### Definitions

For two variables `Z_i` and `Z_j` with means `m_i`, `m_j`:

```
Cross-covariance:
C_ij(h) = E{ Z_i(u) · Z_j(u+h) } − m_i · m_j

Cross-variogram:
2γ_ij(h) = E{ [Z_i(u+h) − Z_i(u)] · [Z_j(u+h) − Z_j(u)] }

Cross-correlogram:
ρ_ij(h) = C_ij(h) / [ σ_i(−h) · σ_j(+h) ]
```

With second-order stationarity, `ρ_ij(h) = C_ij(h) / sqrt(C_ii(0)·C_jj(0))`.

The **pseudo-cross-variogram** is a different function:

```
g_ij(h) = ½ · E{ [Z_i(u) − Z_j(u+h)]² }
```

It is nonnegative and generally asymmetric. It is useful when the two variables are not sampled together, but it is **not** the same as the cross-variogram. It is only meaningful when the variables have comparable means (or are standardized); otherwise `g_ij(h)` tends to `(m_i − m_j)²/2` instead of zero, and it includes the mean difference. It also has its own positive-definiteness conditions (Myers, 1991). Do not mix pseudo-cross-variograms and cross-variograms in one model.

### Symmetry and lag effects

The cross-covariance and cross-correlogram are generally **asymmetric in the lag direction**:

```
C_ij(h) = C_ji(−h)
ρ_ij(h) = ρ_ji(−h)
but C_ij(h) ≠ C_ij(−h) in general
```

The cross-variogram is **symmetric** in both variable order and lag sign:

```
γ_ij(h) = γ_ji(h) = γ_ij(−h)
```

This is the key difference. A **lag effect** — one variable leading or lagging another along a direction — appears as a cross-covariance peak shifted away from `h = 0`, and as `C_ij(h) ≠ C_ij(−h)`. The cross-variogram averages the two directions:

```
γ_ij(h) = C_ij(0) − [C_ij(h) + C_ij(−h)] / 2
```

so it cannot show the lag effect. If a lag effect is suspected, inspect and model the **cross-covariance**, not only the cross-variogram. Standard cokriging and the usual symmetric LMC cannot reproduce an asymmetric cross-covariance; a lag-shift model or software that supports asymmetric cross-covariance is needed.

### Estimation

Cross-variogram estimator:

```
γ_ij(h) = 1/(2N_ij(h)) · Σ [z_i(u_α+h) − z_i(u_α)] · [z_j(u_α+h) − z_j(u_α)]
```

This requires both variables to be observed at both ends of the pair. With heterotopic data, `N_ij(h)` can be much smaller than the direct pair counts, and the estimate can be noisy or biased. Inspect the pair count at every lag.

Cross-covariance estimator, using lag-specific means to avoid bias:

```
C_ij(h) = 1/N_ij(h) · Σ z_i(u_α) · z_j(u_α+h) − m_i(−h) · m_j(+h)
```

where `m_i(−h)` is the mean of variable `i` at the tail locations and `m_j(+h)` is the mean of variable `j` at the head locations. This estimator can use heterotopic pairs where only one variable is present at each end, but the pair set must be inspected.

Cross-correlogram estimator:

```
ρ_ij(h) = C_ij(h) / [ s_i(−h) · s_j(+h) ]
```

using lag-specific standard deviations, or the stationary form with the two variances.

Pseudo-cross-variogram estimator:

```
g_ij(h) = 1/(2N(h)) · Σ [z_i(u_α) − z_j(u_α+h)]²
```

This can use pairs even when the variables are not colocated, but it does not reduce to the cross-variogram and requires its own validity check.

Practical rules:

- use the same lag spacing, direction tolerance and band width as the direct variograms;
- always show the number of pairs;
- do not interpret cross functions beyond about half the field width;
- compute directional cross functions or cross-variogram maps to check anisotropy;
- fit the direct and cross functions jointly, not independently.

### Bounds and validity

Cauchy–Schwarz gives:

```
|C_ij(h)| ≤ sqrt( C_ii(0) · C_jj(0) )
|γ_ij(h)| ≤ sqrt( γ_ii(h) · γ_jj(h) )
|ρ_ij(h)| ≤ 1
```

The point correlation at zero lag is:

```
ρ_ij(0) = C_ij(0) / sqrt( C_ii(0) · C_jj(0) )
```

and lies in `[−1, 1]`.

A cross-variogram may be **negative**; a direct variogram cannot. A negative cross-variogram means that an increase in one variable is associated on average with a decrease in the other. The cross-variogram sill is the collocated cross-covariance `C_ij(0)`, which may be negative. Do not treat a negative cross-variogram as an error.

The Cauchy–Schwarz bounds are necessary but not sufficient for a valid joint model. They must hold for every lag and every fitted structure, and the full set of direct and cross functions must be positive definite.

### Cross h-scatterplots and maps

- **Cross h-scatterplot:** plot `z_i(u)` against `z_j(u+h)` for a lag class. Inspect correlation, outliers, heteroscedasticity and any shift.
- **Cross-variogram map:** map `γ_ij(h)` over lag vectors to reveal directional structure and anisotropy. Remember it is symmetric.
- **Cross-covariance map:** map `C_ij(h)` to detect a lag effect (a peak away from the origin).

### Cross-variogram modelling and the LMC

When the LMC is fitted to cross-variograms:

```
γ_ij(h) = Σ_l b_ij^l · g_l(h)
```

The total cross-variogram sill is `Σ_l b_ij^l` (for structures that reach a sill). For a symmetric cross-covariance, with normalized structures `g_l(0) = 0` and `g_l(∞) = 1`:

```
C_ij(h) = Σ_l b_ij^l · [1 − g_l(h)]
C_ij(0) = Σ_l b_ij^l
```

If the basic structures are not normalized, rescale the coefficients accordingly.

Constraints:

- each coefficient matrix `B_l = [b_ij^l]` must be positive semi-definite;
- for every structure, `(b_ij^l)² ≤ b_ii^l · b_jj^l`;
- a structure present in a cross-variogram must be present in both corresponding direct variograms; it may be absent from a cross-variogram even when present in the direct ones;
- the cross-variogram can have a negative sill; the matrix must still be positive semi-definite;
- the standard LMC is symmetric and cannot represent a lag effect; if the cross-covariance is asymmetric, a more general model is required.

### Cross-variography workflow

1. Decide which variable pairs are geologically and economically related.
2. Check the sampling pattern: isotopic, partially heterotopic, or sparse pairs.
3. Compute cross h-scatterplots and directional cross-variograms or cross-covariances.
4. Check pair counts, signs, Cauchy–Schwarz bounds and symmetry.
5. Inspect the cross-covariance for a lag effect before assuming symmetry.
6. Fit the direct variograms first, then the cross functions with the same structures.
7. Assemble and check every `B_l` for positive semi-definiteness.
8. Validate the joint model by cokriging cross-validation or co-simulation.
9. If data are heterotopic, consider imputation (see **Multivariate Data Imputation**) or use the appropriate cross estimator; do not silently drop pairs.

### Cross-function QC checklist

- [ ] The relevant variable pairs are identified and justified.
- [ ] Sampling is isotopic, or the chosen cross estimator is appropriate for heterotopic data.
- [ ] Cross h-scatterplots were inspected.
- [ ] Cross-variograms or cross-covariances are directional and use the same lags as the direct functions.
- [ ] Pair counts are shown; sparse lags are not driving the model.
- [ ] Cross-variogram signs and Cauchy–Schwarz bounds are checked.
- [ ] Cross-covariance asymmetry and lag effects were tested.
- [ ] Direct and cross functions were fitted jointly with common structures.
- [ ] Every LMC coefficient matrix is positive semi-definite.
- [ ] The joint model was validated by cokriging or co-simulation.

## Permissible variogram and covariance models

A kriging model must be **positive definite** (covariance) or **conditionally negative definite** (variogram). A function that is merely non-negative at each lag is not sufficient. Use known permissible models; do not fit arbitrary polynomials or hand-drawn curves.

Let `C0` be the nugget, `C` the structured sill, `a` the range, and `h` the lag. Standard forms:

| Model | Variogram `γ(h)` | Sill | Notes |
| --- | --- | --- | --- |
| **Nugget** | `C0` for `h > 0`, `0` at `h = 0` | `C0` | Discontinuity at origin; measurement error + short-scale variability |
| **Spherical** | `C0 + C[1.5(h/a) − 0.5(h/a)³]`, `h ≤ a`; `C0 + C`, `h > a` | Yes | Linear near origin; reaches sill at `a`; tangent hits sill at `2a/3` |
| **Exponential** | `C0 + C[1 − exp(−3h/a)]` (practical-range form) | Yes, asymptotic | Linear near origin; `a` is the practical range (95% of sill) |
| **Gaussian** | `C0 + C[1 − exp(−3h²/a²)]` (practical-range form) | Yes, asymptotic | Parabolic at origin; very continuous; can cause negative weights and unstable matrices |
| **Power / linear** | `C0 + c·h^ω`, `0 < ω < 2`; `ω = 1` is linear | No | No covariance counterpart; use for trend-like or fractal continuity |
| **Logarithmic / de Wijsian** | `C0 + 3α·ln(h)` (regularized forms differ) | No | Historical; singular at origin; must be regularized; limited modern use |
| **Hole effect (sine)** | `C0 + C[1 − sin(r)/r]`, `r` in radians | Yes | Valid in 3-D; models cyclic/repetitive structure |
| **Hole effect (cosine)** | `C0 + C[1 − cos(h/λ)]` | Yes | Valid only in 1-D; use for a strong directional cycle |
| **Damped hole effect** | `C0 + C[1 − exp(−3h/a)·cos(2πh/λ)]` | Yes | Combines decay with cyclicity; common in stratigraphic data |
| **Cubic** | Polynomial in `h/a` on `[0,a]`, `C0+C` beyond | Yes | Valid transition model; smoother near origin than spherical |
| **Pentaspherical** | `C0 + C[15/8(h/a) − 5/4(h/a)³ + 3/8(h/a)⁵]` | Yes | Valid transition model; rarely needed |
| **Stable** | `C0 + C[1 − exp(−(h/a)^α)]`, `0 < α ≤ 2` | Yes | Generalizes exponential (`α=1`) and Gaussian (`α=2`) |
| **Matérn** | `C0 + C[1 − (2^(1−ν)/Γ(ν))(h/a)^ν K_ν(h/a)]` | Yes | Extra smoothness parameter `ν`; valid, but less common in mining software |

**Range parameterization warning.** Software differs. Some use the practical range (95% of sill); others use a scale parameter where the practical range is `3a` (exponential) or `a√3` (Gaussian). Always confirm which convention the software uses before copying parameters between packages.

Model behavior near the origin is the main diagnostic:

- **Parabolic** (Gaussian): very continuous; elevation, thickness, smooth surfaces.
- **Linear** (spherical, exponential): typical of grades and most geological variables.
- **Discontinuous** (nugget): measurement error or very short-scale variability.
- **No sill** (power, logarithmic): trend or unbounded dispersion.

## Nested structures

A nested model is a positive sum of permissible models:

```
γ(h) = C0 + Σ_i C_i · γ_i(h; a_i)
```

Any positive linear combination of permissible models is permissible. This lets one model several scales of geological control.

Guidelines:

- **Fit the nugget first**, preferably from the downhole variogram and QA/QC, then hold it fixed across directions.
- **Add structures from short to long range.** Each structure should correspond to a geological control or scale, not to a kink in the experimental points.
- **Be parsimonious.** More than three nested structures is rare; overfitting the experimental variogram rarely improves estimates. A simpler model that captures the main features is preferred.
- **Same structures in every direction** for geometric anisotropy: same number, same model type and same sill per structure, with ranges allowed to differ. Different structures may have different anisotropies only if the software supports it and the data justify it.
- **Sill versus sample variance.** The sill should be consistent with the sample variance, but the sample variance is a dispersion variance for the finite domain, not the stationary variance. It underestimates the sill when the domain is comparable to the range and overestimates it when a trend is present.
- **Do not back-transform variograms.** A model fitted to normal scores or logs is not the variogram of the original variable; fitting in transformed space and back-transforming the model is discouraged.

## Anisotropy

### Geometric anisotropy

Same sill in all directions, different ranges. The variogram is an ellipse in 2-D or an ellipsoid in 3-D. Reduce the lag vector to an equivalent isotropic distance:

```
h' = sqrt[(h_x/a_x)² + (h_y/a_y)² + (h_z/a_z)²]
```

Then evaluate the isotropic model at `h'`. Rotate the data so that `x, y, z` align with the principal anisotropy axes before applying the ranges.

### Zonal anisotropy

The sill changes with direction while the range stays roughly constant, or the variogram never reaches the global sill in one direction. A pure coordinate transformation cannot represent it. Practical treatments:

- add an extra structure that acts only in the direction of lower sill (with a very long or infinite range in the other directions);
- model it as geometric anisotropy with a very long range in the deficient direction;
- let software use an explicit zonal model if available.

Most real deposits are a mixture of geometric and zonal anisotropy.

### How to find the anisotropy axes

1. **Start from geology.** Bedding, foliation, faults, shear fabric, stratigraphy, channel orientation, flow direction or mineral zoning usually indicate the principal directions. The ellipsoid of continuity should parallel a recognizable geological feature.
2. **Compute directional variograms in many directions.** At least four in 2-D; six to eight or more in 3-D (for example every 22.5°). Use the smallest angular tolerance that still gives stable variograms.
3. **Build a variogram surface/map.** Contour `γ(h)` on a grid of lag vectors `(h_x, h_y)`. The elongation of the contours reveals the anisotropy ellipse directly. This is often clearer than fitting individual directional variograms.
4. **Use a rose diagram.** For each direction, find the distance at which the variogram reaches a chosen value (any well-defined contour works), then plot those distances radially and fit an ellipse.
5. **Check intermediate directions.** A model built from only the principal axes must reproduce variograms in directions between them. If it does not, the axes or the model are wrong.
6. **Confirm the vertical direction separately.** Vertical continuity is often very different from horizontal; the downhole variogram is the best guide to the vertical range and nugget.
7. **Respect the data configuration.** Exploration data may only support variograms in certain directions. "Omnidirectional" is not proof of isotropy; it is a statement that the data cannot resolve direction.

### Directional tolerance

Too wide blends directions and hides anisotropy; too narrow produces erratic variograms from too few pairs. Try several tolerances and use the smallest one that still yields interpretable structure. Document the tolerance, lag spacing and band width.

## Robust estimators — and why they are not kriging models

Robust estimators reduce the influence of outliers and skew when *inferring* continuity. They are not automatically valid variogram models.

| Estimator | Definition (per lag) | Use |
| --- | --- | --- |
| **Matheron** (classical) | `γ = 1/(2N) Σ (z_i − z_j)²` | Standard; sensitive to outliers |
| **Cressie–Hawkins** | `2γ = [ (1/N) Σ |z_i − z_j|^0.5 ]^4 / (0.457 + 0.494/N + 0.045/N²)` | Robust to outliers under near-Gaussian central behaviour |
| **Dowd** | `2γ = 2.198 · [median |z_i − z_j|]²` | Median-based; very robust, more variable |
| **Genton** | `Q_N` based on a 25% order statistic of pairwise differences | Highly robust, location-free |
| **Madogram** | `½N Σ |z_i − z_j|` | Robust structure indicator, not a variogram |
| **Rodogram** | `1/(2N) Σ |z_i − z_j|^0.5` | Very robust, not a variogram |
| **Pairwise relative** | `1/(2N) Σ [(z_i − z_j)/((z_i+z_j)/2)]²` | Handles proportional effect; sill depends on histogram/CV |
| **General relative** | `γ(h)/m(h)²` | Same purpose; lag-mean standardization |
| **Non-ergodic correlogram** | `C(h)/(σ_{−h}·σ_{+h})` | Robust to trends/clustering; often better structured |

**The rule:** these are estimators of continuity, not necessarily permissible models.

- Kriging requires a positive definite covariance or conditionally negative definite variogram for **all** data configurations. Non-negativity at each lag is not enough.
- The experimental variogram — robust or classical — cannot be plugged directly into kriging. A permissible model must be fitted to it.
- The madogram and rodogram are different functions from `2γ`; they have no covariance counterpart and can never drive kriging directly.
- Cressie–Hawkins, Dowd and Genton produce robust lag estimates, but the fitted model must still be a valid spherical/exponential/Gaussian/etc. model.
- Relative variograms are useful for revealing structure under a proportional effect, but their sill is not the variance and they may not be stationary. Use them to guide the model, then fit a permissible model.

**Correct workflow:** compute the classical variogram and one or more robust estimators; compare them; use the robust version to see through outliers; fit a permissible model to the structure you believe; validate the model downstream.

## Linear model of coregionalization (LMC)

For `K` variables, the LMC represents every direct and cross variogram as a linear combination of the same permissible basic structures:

```
γ_ij(h) = Σ_{l=0}^{L} b_ij^l · g_l(h),    i, j = 1…K
```

where:

- `g_l(h)` are permissible variogram models (one nugget plus `L` structures);
- `b_ij^l` are coefficients (sills/slopes) for variables `i, j` and structure `l`;
- each matrix `B_l = [b_ij^l]` must be **positive semi-definite**;
- each `g_l` may have its own anisotropy.

Properties and constraints:

- The direct variogram of variable `i` is `γ_ii(h)`; the cross variogram is `γ_ij(h)`.
- Cross variograms can be negative; their total sill is `Σ_l b_ij^l`, equal to the collocated cross-covariance `C_ij(0)` only when the cross-covariance is symmetric. The sign indicates positive or negative association.
- The cross-variogram is the symmetric part of the cross-covariance: `γ_ij(h) = C_ij(0) − [C_ij(h) + C_ij(−h)]/2`. If the cross-covariance is asymmetric (a lag effect), a symmetric LMC fitted to cross-variograms cannot reproduce it; model the cross-covariance or use a lag-shift formulation.
- A structure present in a cross variogram must be present in both corresponding direct variograms. A structure may be present in a direct variogram and absent from a cross variogram.
- Positive semi-definiteness implies the Cauchy–Schwarz condition for each structure: `b_ii^l · b_jj^l ≥ (b_ij^l)²`.
- Cross variograms require pairs where both variables are observed at both ends. With unequal sampling, compute cross covariances or pseudo-cross-variograms, or impute; the collocated covariance is needed to convert covariance to variogram.
- The number of direct plus cross variograms is `K(K+1)/2`; the inference and joint fitting effort grows quickly.

Fitting procedure:

1. Fit the direct variogram of each variable first, choosing nested structures and ranges.
2. Use the same structures and ranges for all variables; adjust only the coefficients.
3. Fit each cross variogram with those structures. Check the cross-covariance for a lag effect before assuming symmetry.
4. Assemble each `B_l`; check that it is positive semi-definite (all eigenvalues ≥ 0, all principal minors ≥ 0, or Cholesky).
5. If a matrix fails, adjust the offending coefficients or simplify the model until every structure is valid.
6. Check the final model against all direct and cross variograms, against the Cauchy–Schwarz condition, and against the cross-covariance where symmetry is questionable.

The LMC is restrictive but is the standard basis for cokriging and co-simulation. Alternative coregionalization models (Markov, Zhu–Journel) exist and may be preferable when data are scarce; confirm what the software implements.

## Workflow

1. **Define the stationary domain** and the support of the data. Do not mix populations or supports.
2. **Inspect the data configuration**: spacing, directionality, clusters, gaps, outliers, trends.
3. **Compute an omnidirectional variogram** with a well-chosen lag and tolerance; inspect the number of pairs.
4. **Compute directional variograms** or a variogram surface; identify the anisotropy axes with geological support.
5. **Compute the downhole variogram** to estimate the nugget and vertical continuity.
6. **Decide on transformations** (normal scores, indicators, logs) if the variable requires them; model the variogram of the variable actually used. For Gaussian methods, see **Gaussian Transformation**.
7. **Fit a nested permissible model** per domain: nugget first, then structures from short to long range; keep it parsimonious.
8. **Check anisotropy consistency**: same structures and sills across directions for geometric anisotropy; handle zonal components explicitly.
9. **Check the model in intermediate directions**, not only the axes used for fitting.
10. **For multiple variables, compute cross h-scatterplots and cross-variograms or cross-covariances.** Check signs, pair counts, Cauchy–Schwarz bounds and lag effects. Then fit the LMC with common structures and verify that every coefficient matrix is positive semi-definite.
11. **Validate downstream**: kriging or cokriging cross-validation, swath plots and sensitivity of the estimate to plausible alternative models.

## QC checklist

- [ ] Lag spacing, tolerance and band width are documented and sensible.
- [ ] Number of pairs is shown for every lag; sparse lags are not driving the model.
- [ ] Lags beyond half the field width are not interpreted.
- [ ] Directional variograms or a variogram surface were used to test anisotropy.
- [ ] The anisotropy axes have geological support and reproduce intermediate directions.
- [ ] A downhole variogram was used for the nugget.
- [ ] The nugget is consistent with QA/QC and is the same in all directions.
- [ ] The model is a sum of permissible models with positive coefficients.
- [ ] The same nested structures are used across directions for geometric anisotropy.
- [ ] Zonal anisotropy is modelled explicitly, not hidden by an arbitrary range.
- [ ] The sill is compared with the sample variance and the difference explained.
- [ ] Trends and outliers were identified and treated consistently.
- [ ] The variogram is for the correct support and variable (no illegal back-transformation).
- [ ] Robust estimators were used for interpretation, not plugged directly into kriging.
- [ ] Cross functions use the correct estimator for the sampling pattern, and pair counts are shown.
- [ ] Cross-variogram signs and Cauchy–Schwarz bounds are checked.
- [ ] Cross-covariance asymmetry and lag effects were tested before assuming symmetry.
- [ ] For the LMC, every coefficient matrix is positive semi-definite, Cauchy–Schwarz holds, and the cross functions are reproduced.
- [ ] The model is validated against at least one alternative plausible model.

## Red flags and stop conditions

Revisit the model when:

- the first lag is arbitrary or the short-range structure is driven by very few pairs;
- the variogram rises above the sill and is being forced with a long-range structure instead of addressing a trend;
- directional variograms were never computed, yet an anisotropic model is used;
- the angular tolerance is so wide that all directions look the same;
- the model has many nested structures fitting every kink;
- the nugget differs between directions, or is set to zero without evidence;
- a power model is used where a covariance-based method needs a sill;
- a robust estimator is fed directly into the kriging system;
- cross-variograms are computed independently of the direct variograms and do not share structures;
- a negative cross-variogram is treated as an error;
- cross-covariance is assumed symmetric without checking for a lag effect;
- pseudo-cross-variograms are mixed with cross-variograms;
- cross functions are computed from too few heterotopic pairs without warning;
- the LMC coefficient matrices are not positive semi-definite;
- cross variograms were computed from unequally sampled data without correction;
- the model is transferred between software without checking range parameterization;
- no alternative model was tested.

## Reporting

Record:

- domain and variable, with support and transformation;
- lag spacing, tolerance, band width and maximum lag;
- omnidirectional, directional and downhole variograms used;
- anisotropy axes, ranges and type (geometric, zonal, mixed);
- nugget, each nested structure (model, sill, range, anisotropy);
- range parameterization convention;
- robust estimators used and why;
- cross functions used (cross-variogram, cross-covariance, cross-correlogram or pseudo-cross-variogram), with estimator and pair counts;
- cross-variogram signs, bounds and lag-effect checks;
- LMC structure matrices, joint positive-definiteness check and reproduction of cross functions;
- software, date and author;
- validation results and sensitivity to alternative models.

## Related skills

The fitted variogram is used by **Kriging**; sample support and compositing are covered by **Compositing**; domain decisions by **Stationarity**; spatially varying anisotropy by **Locally Varying Anisotropy**. Realizations that reproduce the variogram are covered by **Conditional Simulation**, and checking variogram reproduction in realizations is part of **Simulation Validation**. Linear decorrelation of multivariate variables is covered by **PCA and MAF**. Trends that inflate variograms are covered by **Detrending**. Indicator variograms for categorical simulation are covered by **Truncated Gaussian Simulation**. SIS indicator variograms and facies simulation are covered by **Sequential Indicator Simulation**. Compositional data require log-ratio variograms; see **Compositional Data**. The workflow context for the variogram model is covered by **Resource Estimation Workflows**.

## References

- Journel, A.G. and Huijbregts, C.J. (1978). *Mining Geostatistics*. Academic Press.
- Isaaks, E.H. and Srivastava, R.M. (1989). *An Introduction to Applied Geostatistics*. Oxford University Press.
- Goovaerts, P. (1997). *Geostatistics for Natural Resources Evaluation*. Oxford University Press.
- Sinclair, A.J. and Blackwell, G.H. (2002). *Applied Mineral Inventory Estimation*. Cambridge University Press.
- Rossi, M.E. and Deutsch, C.V. (2014). *Mineral Resource Estimation*. Springer.
- Cressie, N. and Hawkins, D.M. (1980). Robust estimation of the variogram: I. *Mathematical Geology*, 12, 115–125.
- Dowd, P.A. (1984). The variogram and kriging: robust and resistant estimators. In *Geostatistics for Natural Resources Characterization*.
- Genton, M.G. (1998). Highly robust variogram estimation. *Mathematical Geology*, 30, 213–221.
- Myers, D.E. (1991). Pseudo-cross variograms, positive-definiteness, and cokriging. *Mathematical Geology*, 23, 805–816.
