---
name: Kriging
description: Apply and validate linear kriging: simple, ordinary, block, universal/trend, external drift, cokriging, collocated and rescaled cokriging; design the search neighbourhood with QKNA; run cross-validation and model validation; avoid conditional bias, negative weights and over-smoothing.
---

# Kriging

Kriging is the best linear unbiased estimator (BLUE) under an assumed spatial model: it chooses weights that minimise the expected squared estimation error. The weights depend on the variogram/covariance and the data geometry, not on the data values.

Kriging is not a single method. The variants differ mainly in what they assume about the mean and what secondary information they use. The search neighbourhood often matters more than the variant.

## Estimator and properties

A linear estimate is:

```
Z*(u) = Σ_i λ_i · z(u_i)
```

Kriging chooses `λ_i` to minimise the estimation variance subject to the unbiasedness constraints of the chosen variant.

Properties:

- **Exact** at data locations (for the same support and no measurement error).
- **Unbiased** globally, under the stated mean model.
- **Minimum variance** among linear unbiased estimators.
- **Smooth**: kriged values have less variance than the data; the amount depends on data density, nugget, range and search.
- **Conditionally biased** in general: high values tend to be overestimated and low values underestimated, even when the global mean is unbiased.
- **Kriging variance** depends on the covariance model and data geometry, not on the data values. It is a ranking of data configuration, not a measure of local uncertainty.

## Kriging systems

Let `C(h)` be the covariance, `γ(h)` the variogram, `μ` the Lagrange multiplier, `V` the block being estimated, and `v_i` the data supports.

### Simple kriging (SK)

The mean `m` is known and stationary. Work with residuals or include the mean explicitly.

```
Σ_j λ_j C(u_i, u_j) = C(u, u_i),        i = 1…n
σ²_SK = C(0) − Σ_i λ_i C(u, u_i)
```

No constraint on the weights. SK is used mainly in simulation and in Gaussian methods where the mean is known (often zero after transformation). Gaussian workflows require the normal score transform first; see **Gaussian Transformation**.

### Ordinary kriging (OK)

The mean is unknown but assumed constant within the search neighbourhood. The weights sum to one.

Covariance form:

```
Σ_j λ_j C(u_i, u_j) + μ = C(u, u_i),     i = 1…n
Σ_j λ_j = 1
σ²_OK = C(0) − Σ_i λ_i C(u, u_i) − μ
```

Variogram form:

```
Σ_j λ_j γ(u_i, u_j) + μ = γ(u_i, u)
Σ_j λ_j = 1
σ²_OK = Σ_i λ_i γ(u_i, u) + μ
```

OK is the workhorse of resource estimation. With a moving neighbourhood it behaves as a locally non-stationary estimator: the implicit mean changes from place to place.

### Kriging with a trend / universal kriging (KT/UK)

The mean is a deterministic function of the coordinates:

```
Z(u) = m(u) + R(u)
m(u) = Σ_{k=0}^{K} a_k · f_k(u)
```

where `f_0(u) = 1` and `f_k` are low-order monomials or other trend functions. The residual `R(u)` has zero mean and covariance `C_R(h)`.

```
Σ_j λ_j C_R(u_i, u_j) + Σ_{k=0}^{K} μ_k f_k(u_i) = C_R(u, u_i)
Σ_j λ_j f_k(u_j) = f_k(u),               k = 0…K
σ²_KT = C_R(0) − Σ_i λ_i C_R(u, u_i) − Σ_k μ_k f_k(u)
```

Guidance:

- Use low-order trends (linear or quadratic). Higher-order polynomials and arbitrary non-monotonic functions are better represented as a long-range random-function component.
- In interpolation with moving neighbourhoods, the choice of trend functions often does not change the estimate; it matters mainly in extrapolation.
- Extrapolation is unreliable and generally unacceptable for resource reporting beyond a limited inferred portion.
- Do not use KT by default. OK with a sensible neighbourhood is usually sufficient; use KT when a trend is geologically real and supported.

### Kriging with an external drift (KED)

A special case of KT with two trend terms:

```
E{Z(u)} = m(u) = a0 + a1 · y(u)
```

where `y(u)` is a secondary variable. The system is the KT system with `K = 1` and `f1(u) = y(u)`.

Requirements:

- `y(u)` varies smoothly in space; otherwise the system is unstable.
- `y(u)` is known at every primary data location and every location to be estimated.
- The linear relationship between `Z` and `y` makes physical sense.
- Use the **residual** covariance `C_R(h)`, not the covariance of the original variable.
- The cross-covariance between `Z` and `Y` plays no role; the primary variable borrows the trend of the secondary.

KED is more common outside mining. In mining, primary data sets are often large and a defensible linear secondary relationship is rare.

### Block kriging

Estimate the average over a block `V` rather than a point. Replace point-to-point covariances on the right-hand side with point-to-block averages, and use the block variance:

```
Σ_j λ_j C(v_i, v_j) + μ = C(v_i, V)
Σ_j λ_j = 1
σ²_BK = C(V, V) − Σ_i λ_i C(v_i, V) − μ
```

where `C(v_i, V)` is the average covariance between data support `v_i` and the block, obtained by discretising the block.

Only variables that average linearly can be block kriged directly. Do not anti-log a block estimate of log-transformed data, and do not treat an indicator block estimate as the block grade. Those require a change-of-support or probabilistic method.

### Other single-variable variants

| Variant | Idea | When used |
| --- | --- | --- |
| **Kriging within strata** | Apply OK/SK separately inside each stratum or domain, using only that domain's data | Domains with hard contacts; prevents smearing |
| **SK with varying local mean (LVM)** | SK on residuals from a known local mean map `m(u)` | Smooth secondary information or a geological trend known everywhere |
| **Factorial kriging** | Split the RF into nested components and estimate or filter each | Signal separation, filtering, geophysics |
| **Indicator / probability kriging** | Krige indicators at thresholds to build a conditional distribution | Categorical or recoverable resources |
| **Lognormal, multi-Gaussian, disjunctive, uniform conditioning** | Non-linear estimators of local distributions | Recoverable resources; outside the linear scope of this skill |

## Choosing the method

| Situation | Reasonable default |
| --- | --- |
| Standard resource estimation, unknown local mean | **Ordinary kriging** with a calibrated neighbourhood |
| Simulation or known stationary mean | **Simple kriging** |
| True, geologically supported trend | **KT/UK** with low-order terms; or detrend and krige residuals |
| Smooth secondary variable with a physical linear relation, known everywhere | **KED** |
| Secondary much denser than primary and genuinely correlated | **Cokriging / collocated cokriging** |
| Primary and secondary equally sampled | Cokriging rarely worth the effort; OK is usually sufficient |
| Hard domain contacts | Krige within domains, or use hard boundary constraints |
| Recoverable resources / local distributions | Non-linear or simulation methods, not linear kriging alone |

## Cokriging

Cokriging estimates a primary variable using primary and secondary data:

```
Z*(u) = Σ_i a_i Z(u_i) + Σ_j b_j Y(v_j)
```

It requires a joint model of `C_ZZ`, `C_YY`, `C_ZY` and `C_YZ` — normally the LMC. The system adds one equation per secondary datum and one Lagrange multiplier per variable.

### Simple cokriging (SCK)

No constraints; means are known or the variables are standardized to zero mean (normal scores). Used in Gaussian and indicator settings.

### Ordinary cokriging (OCK)

The traditional form constrains the primary weights to sum to one and each secondary variable's weights to sum to zero:

```
Σ_i a_i = 1,     Σ_j b_j = 0
```

The zero-sum constraint on secondary weights severely limits the influence of the secondary variable. It is one reason cokriging often disappoints in practice.

### Standardized / rescaled cokriging

Rescale the secondary variable(s) so that their means equal the primary mean, then impose a **single** universality condition:

```
Σ_i a_i + Σ_j b_j = 1
```

This is the "rescaled cokriging" approach (Goovaerts, 1998; also called standardized ordinary cokriging). It avoids the secondary-weights-sum-to-zero restriction and gives the secondary data a more sensible influence. The secondary variable is shifted/scaled to the primary mean (software implementations differ; confirm the exact rescaling).

### Collocated cokriging

Use only the secondary datum at the estimation location:

```
Z*(u) = Σ_i a_i Z(u_i) + b · Y(u)
```

The cross-covariance is simplified with the **Markov model**:

```
C_ZY(h) = B · C_Z(h)
B = (σ_Z / σ_Y) · ρ_ZY(0)
```

where `ρ_ZY(0)` is the collocated correlation coefficient. Only `C_Z(h)` and `C_ZY(h)` are needed; the cross-variogram is not.

Guidance:

- The secondary variable should be smooth; if it is not, using only the collocated value discards useful nearby information.
- Retaining only the collocated secondary datum usually does not change the estimate much, but it can overestimate the cokriging variance — a problem when the variance drives simulation.
- The Markov model is widely used because of its simplicity; it is not a general substitute for a full LMC.

### When cokriging is worthwhile

- The secondary variable is **much denser** than the primary.
- The correlation is strong and physically meaningful.
- The primary is under-sampled relative to the scale of the feature being estimated.

Otherwise the **screen effect** applies: the better-correlated primary data screen the secondary data, their weights become small, and the reduction in variance does not justify the inference and modelling effort. Cokriging is not a way to manufacture information.

## The kriging plan and search neighbourhood

The kriging plan — search geometry, sample limits, sectors, multiple passes and discretisation — often has more influence on the estimate than the choice between OK and its variants.

### Search neighbourhood

- Use an **ellipse/ellipsoid aligned with the variogram anisotropy**, with a radius in each principal direction.
- Do **not** automatically set the radius equal to the variogram range. Data beyond the range still help estimate the local mean in OK, especially as the nugget increases and screening weakens. In sparse areas, increase the search distance to retain enough data.
- For zonal anisotropy, a radius shorter than the long range may be appropriate.
- A practical alternative is a spiral search that retains the `n` closest data regardless of distance.
- Select data by **variogram distance** `γ(u − u_i)` rather than Euclidean distance where the software allows, so data along the direction of maximum continuity are preferred.
- If anisotropy varies locally, a single fixed ellipsoid is only an approximation; make the covariance location-dependent with LVA (see below).

### Locally varying anisotropy (LVA)

Standard kriging assumes one anisotropy for the whole domain. When the direction or magnitude of continuity changes locally, the covariance can be made location-dependent:

- **Hard domains** with a constant variogram each — for abrupt, mappable changes.
- **Local variogram reorientation** — use the local anisotropy at the estimation location and hold it constant within the search neighbourhood; suitable when anisotropy varies smoothly at a scale larger than the data spacing.
- **Shortest-path distances (SPD)** — compute curved distances through the LVA field when anisotropy varies at or below the sample-spacing scale. Non-Euclidean distances do not automatically give a positive-definite covariance; use matrix adjustment or MDS embedding.

The kriging equations do not change; the covariance (or anisotropic distance) does. LVA needs a validated, smooth LVA field and should be compared with a stationary model. See **Locally Varying Anisotropy**.

### Sectors and sample limits

- Split the search into quadrants (2-D) or octants (3-D), retaining a maximum number of data per sector. This reduces the influence of clustered data and acts like declustering in the estimate.
- On regular grids aligned with the estimation grid, quadrant/octant searches can create artificial discontinuities in the estimated map. Consider disabling sectors or offsetting the grid.
- **Minimum samples:** at least the number of constraints (`K+1`); for OK that is one, but in practice about 10 is a reasonable minimum. Use more where data are clustered so that one or two close data do not screen everything.
- **Maximum samples:** more data give a smoother estimate with smaller, more similar weights. Limit the number for local detail; allow more for long-range structures. About 25 data in 2-D and 50 in 3-D is a reasonable upper range; beyond that the estimate often changes little.
- **Minimum drillholes / samples per sector:** prevents a single hole or cluster from dominating.

### Multiple passes

A common plan uses several passes with increasing search radius (and sometimes relaxed sample limits), filling blocks that the first pass could not estimate. Document the pass logic; it changes the amount of smoothing and conditional bias.

### Block discretisation and boundaries

- Discretise blocks finely enough that the point-to-block covariance is stable (typically 3×3×3 or more, depending on block/variogram scale).
- Respect hard domain boundaries: do not let data cross a hard contact. Soft contacts may share data or use cokriging/mixing models.

## QKNA: quantitative kriging neighbourhood analysis

QKNA evaluates kriging performance block by block using:

| Metric | Meaning | Desired |
| --- | --- | --- |
| **KV** (kriging variance) | Minimised estimation error variance | Low |
| **KE** (kriging efficiency) | `1 − KV / (σ² − γ̄(V,V))`, where `γ̄(V,V)` is the average variogram within the block; local R²-like measure | High; can be negative |
| **SE** (statistical efficiency) | `GSKV / KV`, where `GSKV` is the global simple kriging variance; how close to the unconstrained SK variance | Close to 1 |
| **SR** (slope of regression) | Slope of true value regressed on estimate; conditional bias | Close to 1 |
| **NW** (negative weights) | Average magnitude of negative weights | Small; total magnitude ≲5% of unit weight |
| **WM** (weight to the mean) | `1 − Σλ` under SK; influence of the mean | Small; large means data-poor/smooth |

Interpretation:

- `SR < 1` means high values are overestimated and low values underestimated — conditional bias. This is inherent to OK/KT with restricted search; SK has `SR = 1` by construction.
- `KE` and `SE` improve with more data and larger blocks. They are diagnostics of data configuration, not objective functions for selecting block size or search radius.
- `NW` grows as more data are included and as continuity increases. Small negative weights are usually harmless; large ones applied to outliers can produce impossible estimates.

Limitations:

- QKNA measures improve monotonically as more data are added and as block size increases, reaching asymptotes. They therefore **do not definitively select** the search radius or block size.
- Use QKNA to understand performance and compare plausible plans, alongside cross-validation, validation plots and mining considerations.
- Search radius should follow the medium-to-long-range anisotropy; multiple-pass searches are common and QKNA can help design them.
- Do not “fix” negative weights blindly; doing so can introduce conditional bias.

## Negative weights and the screen effect

Negative weights arise from data geometry combined with strong continuity (low nugget) and from having to honour the unbiasedness constraint. They are mathematically optimal but can be problematic for grades.

- A negative weight on a low value raises the estimate; on a high value it lowers it. With an outlier, the estimate can fall outside the data range or even become negative.
- The **screen effect**: data close to the estimated location screen more distant data; screened data can receive small negative weights.
- With many data and no outliers, negative weights are usually a small fraction of total weight and can be tolerated.
- Mitigate by using more data, sector searches, treating outliers separately, or choosing a less continuous model. Constrained kriging exists but can introduce bias; use with caution and document.

## Cross-validation

Cross-validation tests the estimation procedure at known locations.

### Procedures

1. **Leave-one-out:** remove one datum, estimate at its location with the remaining data using the same kriging plan, compare estimate with the removed value. Repeat for all data.
2. **Subset / held-out:** remove 40–50% of the data, estimate them from the rest. More realistic for block-scale performance but reduces the conditioning data.
3. **Hole-out:** remove an entire drillhole and re-estimate it from the others. Tests spatial prediction rather than within-hole interpolation.
4. **Multiple scales:** repeat at the dense and sparse parts of the dataset. A single global summary can hide poor local performance.

For exploration data, do not use other samples from the same drillhole when re-estimating a sample; that mimics the wrong data spacing (Sinclair and Blackwell).

### Metrics and plots

- Mean error (bias): should be near zero.
- MAE, MSE, RMSE.
- Correlation between estimates and true values.
- Slope of the regression of true on estimate (or estimate on true): departure from 1 indicates conditional bias.
- Histogram and Q-Q plot of errors; scatterplot of estimate vs true.
- Spatial map of residuals: reveals areas of systematic over/under-estimation and search problems.
- Misclassification at the cut-off: ore sent to waste and waste sent to ore; false positives/negatives.
- Conditional expectation curves by grade class.

### Caveats

- Cross-validation is at **sample support**, not block support; it does not validate the block estimate directly.
- It cannot validate the sill, the nugget or behaviour at lags shorter than the sample spacing.
- It is generally **not sensitive enough** to distinguish similar variogram models; search parameters, sample limits and sectors are often more consequential.
- Re-estimating samples is not the same as predicting unsampled blocks; the best cross-validation score does not guarantee the best model.
- Clustered data and outliers can dominate the summary statistics.
- Use cross-validation as one diagnostic among several, not as an automatic optimiser.

## Model validation

Validate the final model globally, locally and visually. Use the same composites and domains as the estimate, and compare against **declustered** data statistics.

### Global checks

- Mean grade and variance versus declustered data, per domain, without a cut-off.
- Histograms and Q-Q plots of model versus data.
- Degree of smoothing: compare the model variance with the expected SMU distribution from the volume–variance relationship.
- Grade–tonnage curves against the predicted SMU curve.
- Contained metal and tonnage against the resource report.

### Local checks

- **Swath plots:** average declustered data (often a nearest-neighbour estimate) versus model grade in slices along northing, easting and elevation. Slice width must be large enough to give a stable average. Look for systematic over/under-estimation and trends.
- **Contact profiles:** grade versus distance from a geological contact; check that the model reproduces the imposed contact behaviour and does not over-smooth or bleed across hard boundaries.
- **Visual sections and plans:** blocks and composites at the same scale and colour scheme; check for artefacts, isolated high grades, and unreasonable extrapolation.
- **Difference maps** between the model and a prior or alternative model; explain the differences by data, domaining or method.

### Reconciliation

Where production data exist, reconcile long-term model, short-term model, grade control, mine report and mill feed. Simple factors:

```
F1 = short-term / long-term
F2 = grade-control / short-term
F3 = mine-reported / grade-control
F4 = received-at-mill / mine-reported
FLTM = F1 × F2 × F3 × F4 = received-at-mill / long-term
```

A factor > 1 implies underestimation; < 1 implies overestimation. Reconciliation is the strongest test of a model, but it requires reliable tonnage and head-grade measurement.

### Kriging variance caveat

The kriging variance is independent of the data values. Two locations with the same data geometry get the same variance even if one is surrounded by consistent values and the other by wildly different values. It is a data-geometry ranking index, not a local uncertainty measure. Use simulation, indicator kriging or other conditional-distribution methods when local uncertainty matters.

## Workflow

1. **Define domains and support.** Estimate within stationary domains, using the correct composites and hard/soft boundary rules.
2. **Use the variogram model** fitted for each domain; confirm range parameterization and anisotropy.
3. **Choose the estimator** from the decision table; default to OK unless there is a clear reason otherwise.
4. **Design the kriging plan:** search ellipsoid, sectors, min/max samples, passes, discretisation and boundary handling.
5. **Run QKNA and a few plausible plans**; inspect KV, KE, SE, SR, NW and WM maps.
6. **Cross-validate** at sample support and, if possible, by hole-out or subset; inspect spatial residuals, not only global statistics.
7. **Estimate the model** and validate globally, locally and visually.
8. **Test sensitivity** to variogram, search and method; explain material differences.
9. **Reconcile** against production where available.
10. **Document** every parameter and decision.

## QC checklist

- [ ] Domains and boundary rules are respected; no data cross hard contacts.
- [ ] The variogram model is the one fitted for the domain and support.
- [ ] The estimator matches the mean assumptions and the task.
- [ ] Search ellipsoid follows the anisotropy; radii are justified, not defaulted to the range.
- [ ] Sectors, minimum/maximum samples and drillhole limits are set and documented.
- [ ] Multiple passes, if used, are logical and documented.
- [ ] Block discretisation is adequate.
- [ ] QKNA metrics are inspected; SR and NW are acceptable or explained.
- [ ] Cross-validation is run with the same plan; spatial residuals are inspected.
- [ ] Global mean and variance reproduce the declustered data.
- [ ] Swath plots and contact profiles show no systematic bias.
- [ ] Grade–tonnage curves are compared with the expected SMU curve.
- [ ] Visual sections/plans have been reviewed at an appropriate scale.
- [ ] Results are compared with a prior or alternative model; differences are explained.
- [ ] Reconciliation with production is performed where possible.
- [ ] Kriging variance is not presented as local uncertainty.
- [ ] All parameters, software and date are recorded.

## Red flags and stop conditions

Revisit the estimate when:

- the search radius is a software default or simply equal to the variogram range;
- the search neighbourhood is so large that most blocks use the same distant data;
- the neighbourhood is so small that many blocks fall back to the mean or nearest neighbour;
- `SR` is far below 1 or negative weights are large and concentrated on outliers;
- cross-validation shows systematic spatial residuals or a strong slope departure;
- the model mean differs from the declustered data mean without explanation;
- the model histogram is drastically smoother than the expected SMU distribution;
- grade–tonnage curves diverge from the predicted SMU curve;
- swath plots or contact profiles show persistent bias;
- cokriging is used when primary and secondary are equally sampled;
- KED uses a rough secondary variable or one not known at all estimation locations;
- kriging variance is used as a local confidence interval;
- no sensitivity to variogram or search has been tested.

## Reporting

Record:

- domain, variable, support and composites used;
- estimator and its mean/trend assumptions;
- variogram model and anisotropy;
- search ellipsoid, sectors, min/max samples, passes and discretisation;
- boundary handling (hard/soft, data sharing);
- QKNA summary and the chosen plan;
- cross-validation method, metrics and spatial diagnostics;
- global and local validation results;
- reconciliation factors where available;
- sensitivity tests and material differences;
- software, date and author.

## Related skills

Kriging depends on the **Variography** model, **Compositing** support, **Stationarity** domains, **Locally Varying Anisotropy** where continuity is non-stationary, and **Declustering** (for validation statistics). Kriging also provides the ranking variable for **Localization**. Conditional simulation uses kriging for conditioning and local uncertainty; see **Conditional Simulation**. Simulation validation compares the ensemble mean with kriging; see **Simulation Validation**. MGK builds a probabilistic estimate from kriging of normal scores; see **Multigaussian Kriging**. Explicit trend modeling before kriging is covered by **Detrending**. Cokriging of compositions is covered by **Compositional Data**. The end-to-end sequencing of database work, domaining, transforms, estimation and validation is covered by **Resource Estimation Workflows**.

## References

- Journel, A.G. and Huijbregts, C.J. (1978). *Mining Geostatistics*. Academic Press.
- Isaaks, E.H. and Srivastava, R.M. (1989). *An Introduction to Applied Geostatistics*. Oxford University Press.
- Goovaerts, P. (1997). *Geostatistics for Natural Resources Evaluation*. Oxford University Press.
- Goovaerts, P. (1998). Ordinary cokriging revisited. *Mathematical Geology*, 30, 21–42.
- Sinclair, A.J. and Blackwell, G.H. (2002). *Applied Mineral Inventory Estimation*. Cambridge University Press.
- Rossi, M.E. and Deutsch, C.V. (2014). *Mineral Resource Estimation*. Springer.
- Vann, J., Jackson, S. and Bertoli, O. (2003). Quantitative kriging neighbourhood analysis for the mining geologist. *5th International Mining Geology Conference*.
- Barboza, I. and Deutsch, C.V. (2024). Quantitative Kriging Neighborhood Analysis (QKNA). *Geostatistics Lessons*. https://geostatisticslessons.com/lessons/qkna
