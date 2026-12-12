---
name: Truncated Gaussian Simulation
description: Simulate categorical variables with truncated Gaussian (TGS), truncated pluri-Gaussian (TPGS) and hierarchical truncated pluri-Gaussian (HTPG) methods; define truncation rules and trees, compute thresholds, derive latent variograms, impute latent values and validate categories.
---

# Truncated Gaussian and Plurigaussian Simulation

Truncated Gaussian methods simulate categorical variables by truncating one or more continuous Gaussian latent variables. They are cell-based, condition easily to categorical data, and allow geological contacts and ordering to be imposed through a truncation rule.

The family has three levels:

| Method | Latent variables | Truncation rule | Typical use |
| --- | --- | --- | --- |
| **TGS** (truncated Gaussian) | One | Thresholds on one Gaussian variable | Ordered categories: layers, weathering zones, grade classes |
| **TPGS** (truncated pluri-Gaussian) | Several | Regions in a 2D/3D truncation mask | Cross-cutting and discordant units, erosional surfaces, ordered sequences |
| **HTPG** (hierarchical TPGS) | Several, arbitrary | Decision tree of thresholds | Many categories with complex contact relationships |

Categorical models usually come first and define the domains for continuous variables, so their uncertainty propagates into every downstream estimate.

## Shared principles

All truncated Gaussian methods follow five steps:

1. define the truncation rule;
2. map the categorical spatial continuity to the latent Gaussian variables;
3. assign/impute latent Gaussian values at the categorical data locations;
4. simulate the latent Gaussian variables at all grid nodes;
5. truncate the simulated Gaussian values to categorical realizations.

The truncation rule is the most important step. It controls the possible contacts, the ordering of categories and, ultimately, the geological realism. Geological expertise should drive it; transition probabilities can support the decision.

The resulting categorical realizations should reproduce:

- the categorical proportions;
- the indicator variograms (two-point continuity);
- the transition probabilities and contacts;
- the conditioning data.

## Truncated Gaussian simulation (TGS)

### Concept

A single standard Gaussian latent variable `Y(u)` is partitioned by thresholds into ordered categories. If the categories are `b_1, …, b_B` in order:

```
X(u) = b_i   if   t_{i−1} < Y(u) ≤ t_i
```

with `t_0 = −∞` and `t_B = +∞`.

Thresholds follow from the cumulative proportions:

```
t_i = G⁻¹( Σ_{j=1}^{i} p_j )
```

where `G⁻¹` is the inverse standard normal CDF and `p_j` is the global proportion of category `j`.

### When to use

TGS is appropriate when the categories are ordered and transition in a simple sequence — a layered deposit, a weathering profile, or ordered grade classes. It is simple and robust, but it cannot represent cross-cutting units, erosional surfaces or complex contact relationships.

### Limitation

A single ordered sequence cannot represent a dike cutting layered rocks, or two layered sequences separated by an erosion surface. Additional latent variables and a more complex truncation rule are required.

## Truncated pluri-Gaussian simulation (TPGS)

### Concept

TPGS uses `K` independent standard Gaussian latent variables `Y(u) = (Y_1,…,Y_K)`. The truncation rule `M_θ` maps the K-dimensional Gaussian space to the categories:

```
M_θ : R^K → B
```

Each category occupies a region `C_i` of Gaussian space; the category proportion is the integral of the multivariate Gaussian density over that region:

```
p_i = ∫_{C_i} φ(y) dy
```

The regions are defined by the truncation mask. For two latent variables and four categories, the mask is a 2D partition; for three variables it is a 3D partition.

### What it adds

TPGS can represent:

- cross-cutting/discordant units such as intrusions or dikes;
- erosional surfaces separating sequences;
- ordered layers within a larger framework;
- different spatial continuity for different units.

Conventional TPGS applications are mostly limited to two or three latent variables because the truncation mask becomes difficult to visualise and interpret in higher dimensions. This is a practical limitation, not a theoretical one.

### Example

A layered sequence cut by an intrusion can use two variables: `Y_1` separates the intrusion from the layered rocks; `Y_2` orders the layers. Adding an erosional surface and a second layered sequence requires more variables and a mask that is no longer easy to draw in 2D.

## Hierarchical truncated pluri-Gaussian (HTPG)

HTPG replaces the mask with a **decision tree**.

### Tree structure

- Every **parent (non-leaf) node** represents a Gaussian latent variable and applies one or more thresholds.
- Every **leaf** is a category; there is exactly one leaf per category.
- There are `B − 1` thresholds in total, and the number of Gaussian variables satisfies `K ≤ B − 1`.
- The regions `C_i` are axis-parallel hyper-rectangles in Gaussian space.
- A category is reached only if all inequality conditions along its branch are satisfied.

The tree makes the geological logic explicit and scales to many categories and variables.

### Example

For seven categories representing a tilted layered sequence cut by a dike and overlain by a younger layered sequence after erosion:

- `Y_1` separates the younger layers (1, 2, 3) from the older sequence and dike (4, 5, 6, 7);
- `Y_2` separates the dike (4) from the older layers (5, 6, 7);
- `Y_3` orders the younger layers (1, 2, 3);
- `Y_4` orders the older layers (5, 6, 7).

Thresholds on each variable are calculated from the proportions of the categories relevant to that node:

```
t_j = G⁻¹( Σ_{i∈B_{k,j}} p_i / Σ_{i∈B_k} p_i )
```

where `B_k` is the set of categories below node `k` and `B_{k,j}` is the subset below threshold `t_j`.

### Designing the tree

Use geological expertise first:

- separate sets of categories that do not belong together (for example across an erosional surface);
- place cross-cutting/discordant categories (intrusions, dikes) at the appropriate node;
- order layered categories in their depositional sequence;
- place background or host categories at the appropriate end of the tree.

Support the decision with data:

- **transition probabilities** along drillholes, upwards and downwards, reveal contacts and asymmetry;
- the transition matrix can be rescaled to emphasise off-diagonal contacts;
- **MDS + minimum spanning tree** visualisation of the transition dissimilarity helps show which categories are related, ordered or discordant.

Transition probabilities and MDS/MST are aids to interpretation, not a blind automatic rule. The geologist must decide the tree.

## Accounting for non-stationarity

Categorical variables are often non-stationary. Two options exist:

### Locally varying thresholds (preferred)

Simulate a stationary Gaussian random function and adjust the thresholds locally to match the local proportions:

```
t_j(u) = G⁻¹( Σ_{i∈B_{k,j}} p_i(u) / Σ_{i∈B_k} p_i(u) )
```

This is the simplest and most flexible option; it works with any truncation tree.

### Non-stationary Gaussian random function

Use fixed thresholds and a Gaussian random function with locally varying mean and covariance. This is more restrictive: at most two thresholds per latent variable can be matched, and an inversion is needed to find the local mean and variance. It has fewer degrees of freedom and may not reproduce the proportions when a variable has more than two thresholds.

### Trends and indicator variograms

When local proportions follow a trend, the raw indicator variogram includes the trend continuity. Using it directly to derive the latent variogram double-counts the trend and produces models that are too continuous.

Correct approach:

1. compute the indicator **residual** variogram (remove the trend);
2. standardize and model it;
3. rescale it to the sill implied by the declustered proportion of the category;
4. use the residual variogram as input to the latent-variogram inversion.

## Mapping spatial structure to the latent variables

Only the categorical indicator variograms can be calculated from data. The latent Gaussian variograms cannot be observed and cannot simply be set equal to the indicator variograms.

The relationship is:

```
C_{1i,1j}(h) = E[1_i(u) · 1_j(u+h)] = ∫_{C_i} ∫_{C_j} φ_h(u,v) du dv
```

where `φ_h` is the 2K-variate Gaussian density of the pair of latent vectors. There is no general closed-form solution for arbitrary truncation regions.

### Numerical derivation

HTPG uses a numerical inversion:

- sample many correlated Gaussian pairs at each lag using Monte Carlo simulation;
- truncate them with the rule and compute the resulting indicator variograms;
- compare with the reference indicator variograms;
- optimize the latent correlations at each lag with a line search;
- fit a valid variogram model to the optimized points.

The objective is a weighted, standardized sum of squared differences:

```
O = Σ_j w_j / [p_j(1−p_j)] · [γ_ref,j(h) − γ̂_j(h)]²
```

Standardizing by `p(1−p)` equalizes the importance of categories; weights `w_j` reflect confidence in each reference variogram.

Important:

- the inversion is performed separately in the major, mid and minor directions;
- each lag is optimized independently;
- the fitted model must be checked against the optimized points;
- the predicted indicator reproduction can be checked before running large simulations.

### Hyper-continuity

The derived latent variogram may show extreme continuity at short lags followed by a rapid rise — **hyper-continuity** — which cannot be fitted with standard variogram models.

Causes and remedies:

- the truncation structure constrains which categories can touch and how continuity is shared;
- hyper-continuity is more likely when high-proportion categories are placed near the end of the tree and low-proportion categories are placed late;
- **place low-proportion and high-continuity categories earlier** in the tree;
- **place high-proportion and least-continuous categories closer to the end nodes**;
- if a trade-off is needed, prioritise the proportion criterion;
- rerun the inversion and inspect the fitted points before simulation; the inversion is fast relative to full simulation.

## Imputing latent variables at data locations

The latent variables are a model construct and are not observed; only categories are known. To condition realizations, latent values must be assigned at data locations while satisfying the truncation rule:

```
M_θ(y_i) = x_i
```

Three approaches:

| Method | Idea | Effect |
| --- | --- | --- |
| **Centroid assignment** | Assign the centre of the allowed truncation region | Simple, but wrong spatial structure; artefacts near boundaries; can over- or under-estimate uncertainty |
| **Single realization** | Simulate one latent field conditioned to categories, use it for all realizations | Correct spatial structure but underestimates uncertainty; tends to overstate measured/indicated resources |
| **Multiple imputation** | Generate a new latent realization for each categorical realization | Transfers latent-variable uncertainty into the categorical models; recommended |

### Gibbs sampling

The standard Gibbs sampler updates each latent value from its univariate conditional distribution given neighbouring latent values, rejecting draws that violate the category constraint.

- A restricted neighbourhood is used to keep the covariance matrix small; this approximation affects convergence.
- The standard sampler can drift toward extreme values and fail to converge.
- The propagative Gibbs sampler avoids the matrix inverse and uses all neighbours, but may not converge to the correct covariance for complex rules.
- A **combined** approach — standard Gibbs early, then propagative only — was found to be stable in the guidebook example after about 400 standard iterations, continuing to 2000 iterations.

### Simulated annealing

A flexible alternative swaps latent values between data locations of the same category and minimizes a variogram-mismatch objective.

- Works for complex truncation rules and scattered data;
- can incorporate additional constraints in the objective;
- CPU-intensive (the guidebook example took about 20 minutes for 500,000 iterations);
- may increase short-scale variability.

### Recommendation

Use **multiple imputation**: one imputed latent set per realization. In the guidebook's 3D example, relative to multiple imputation, single-realization imputation overestimated measured+indicated resources by about 13%, while centroid assignment underestimated them by about 17%; a ±15% change is material for project decisions.

## Simulating the latent variables

Any Gaussian random function simulation method can be used:

- sequential Gaussian simulation (most common);
- turning bands;
- LU decomposition;
- moving average;
- Fourier integral method.

The latent variables are simulated independently (they are independent standard Gaussian by construction), then truncated with the rule to produce categorical realizations.

## Workflow

1. Define the categorical domain, categories and any trend in proportions.
2. Build the truncation logic from geology:
   - TGS for a single ordered sequence;
   - TPGS mask for a few variables and simple contacts;
   - HTPG tree for many categories and complex contacts.
3. Support the tree with transition probabilities and MDS/MST visualisation.
4. Compute global or local thresholds from the proportions.
5. Compute indicator variograms; use residual indicator variograms where a trend is present.
6. Derive latent Gaussian variograms by numerical inversion; check fitted points and hyper-continuity.
7. Impute latent variables at data locations with multiple imputation.
8. Simulate latent variables at all grid nodes.
9. Truncate the simulated values to categories.
10. Validate proportions, transition probabilities, indicator variograms, contacts, entropy and resource classification.

## QC checklist

- [ ] The truncation rule/tree reflects geological contacts and chronology.
- [ ] Transition probabilities and MDS/MST were used as supporting evidence.
- [ ] Thresholds reproduce the global or local proportions.
- [ ] Categories with low proportion/high continuity are placed early in the tree.
- [ ] Indicator variograms are modeled; residual variograms are used where a trend exists.
- [ ] Latent variograms are derived by inversion, not copied from indicator variograms.
- [ ] The fitted latent variogram matches the optimized points; hyper-continuity is absent or explained.
- [ ] Latent variables are imputed with multiple imputation.
- [ ] The imputation algorithm converged; convergence diagnostics are inspected.
- [ ] Simulated proportions and transition probabilities match the data.
- [ ] Indicator variograms are reproduced.
- [ ] Contact relationships and asymmetry are reproduced.
- [ ] Uncertainty (entropy) and resource classification are compared with alternative imputation methods.
- [ ] The truncation rule and all parameters are documented.

## Red flags and stop conditions

Revisit the model when:

- the truncation rule permits contacts that are geologically impossible;
- the tree is built only from an automatic data-driven mask;
- thresholds do not reproduce the proportions;
- the indicator variogram is used directly as the latent variogram;
- a trend is present but the raw indicator variogram is used, producing over-continuous models;
- the optimized latent variogram shows hyper-continuity that cannot be fitted;
- high-proportion, low-continuity categories are placed early in the tree;
- latent values are assigned to centroids or a single realization;
- the Gibbs sampler does not converge or drifts to extremes;
- simulated transition probabilities or contacts are wrong;
- uncertainty is assessed from a single imputation;
- resource classification changes materially with the imputation method and is not explained.

## Reporting

Record:

- categories, domain and trend treatment;
- method: TGS, TPGS or HTPG;
- truncation mask or tree, with geological justification;
- transition probabilities and MDS/MST support;
- thresholds, global and local;
- indicator variograms and residual variograms;
- latent variogram inversion method, optimized points and fitted models;
- hyper-continuity assessment;
- imputation method and convergence diagnostics;
- number of imputations/realizations;
- simulation method for latent variables;
- validation of proportions, transition probabilities, variograms and uncertainty;
- resource classification results and sensitivity;
- software, date and author.

## Related skills

Truncated Gaussian methods use **Gaussian Transformation** and **Variography**; the latent variables are simulated with **Conditional Simulation**. Trends in proportions are handled with **Detrending**, and the uncertainty of the resulting categorical models is checked with **Simulation Validation**. SIS is an alternative categorical simulation method; see **Sequential Indicator Simulation**. The decision to simulate categories at all, and how to propagate them to grades, is covered by **Resource Estimation Workflows**.

## References

- Silva, D.S.F. and Deutsch, C.V. (2018). *Guide to Categorical Modeling with HTPG*. CCG Guidebook Series Vol. 23, Centre for Computational Geostatistics, University of Alberta.
- Armstrong, M., Galli, A., Beucher, H., Le Loc'h, G., Renard, D., Doligez, B. et al. (2011). *Plurigaussian Simulations in Geosciences*. Springer.
- Emery, X. (2007). Simulation of categorical variables. In *Geostatistics for Environmental Applications*.
- Madani, N. and Emery, X. (2015). A hierarchical truncated pluri-Gaussian approach. In *Geostatistics*.
- Leuangthong, O. and Deutsch, C.V. (2003). Stepwise conditional transformation for simulation of multiple variables. *Mathematical Geology*, 35, 155–173.
- Galli, A. and Gao, H. (2001). Rate of convergence of the Gibbs sampler for the truncated Gaussian model. *Mathematical Geology*.
