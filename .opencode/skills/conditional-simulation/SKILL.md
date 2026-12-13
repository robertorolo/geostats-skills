---
name: Conditional Simulation
description: Generate conditional and unconditional geostatistical simulations with SGS and turning bands; transform to Gaussian units, condition realizations to data, reproduce histograms and variograms, validate at simulation support and upscale realizations to SMU support, and run univariate or multivariate simulation with the linear model of coregionalization.
---

# Conditional and Unconditional Simulation

Simulation generates plausible spatial realizations of a variable. Unlike kriging, it reproduces the data histogram and the spatial continuity, and it provides a joint model of uncertainty across locations.

- **Unconditional simulation** reproduces the histogram and variogram but ignores the data.
- **Conditional simulation** reproduces the histogram and variogram and honours the data at their locations.

Conditional simulation is used for resource uncertainty, risk analysis, mine planning, recoverable reserves, grade control studies, and testing estimation methods.

## Simulation versus estimation

| Estimation (kriging) | Simulation |
| --- | --- |
| Smooth, best local estimate | Reproduces data variability |
| Histogram and variance are smoothed | Histogram and variogram are reproduced |
| No joint uncertainty | Joint uncertainty across locations |
| Good for trends and visualisation | Good for extremes, risk and planning |
| Exact at data locations | Exact at data locations (simulation support) |

A conditional simulation is not "more accurate" locally than kriging; it is a different product. Kriging minimises local error; simulation represents uncertainty and variability.

## Gaussian framework

Most continuous simulation is Gaussian:

1. Transform the data to normal scores within each stationary domain; see **Gaussian Transformation**.
2. Model the variogram of the normal scores; see **Variography**.
3. Simulate in Gaussian units.
4. Back-transform each realization to original units, with documented tails.
5. Validate histogram, variogram, conditioning and back-transformed statistics.

The multivariate Gaussian is convenient because conditional distributions are Gaussian and are fully described by a conditional mean and variance. That is the basis of SGS.

## Support: simulate fine, validate fine, then upscale

Simulation is usually run at a fine support and then averaged to the SMU. The two supports answer different questions:

- **Simulation support** — does the realization reproduce the data, histogram and variogram?
- **SMU support** — what tonnes and grade are recoverable at the selectivity of mining?

Do not skip either one. A model validated only at simulation support has not been checked for the grade–tonnage curve; a model validated only at SMU support cannot show whether the short-scale structure and data are correct.

### The support ladder

| Support | Example size | Role |
| --- | --- | --- |
| Data (composite) support | 1–2 m downhole | Conditioning data and the variogram |
| Simulation support | 2.5 × 2.5 × 1 m node | The "point" model; fine enough for SMU discretisation |
| SMU support | 12.5 × 12.5 × 2 m | Selective mining unit; cut-off and grade–tonnage |
| Reporting block | model block or panel | Aggregation for reporting only |

"Point support" is relative: the simulation support is usually the composite support, not a mathematical point. Simulating finer than the data is justified only when the variogram has been regularised to that finer support.

### Procedure

1. **Define the SMU and reporting block before the grid.** The SMU follows the mining method and equipment, not the block model size.
2. **Choose an integer discretisation.** Select a simulation grid that fills the SMU exactly, for example 5 × 5 × 2 nodes for a 12.5 × 12.5 × 2 m SMU. Avoid resampling.
3. **Fit the variogram at simulation support.** If the simulation support differs from the composite support, regularise the variogram.
4. **Simulate and condition at simulation support.**
5. **Validate at simulation support:** data honouring, histogram, variogram, E-type versus kriging, accuracy plots.
6. **Back-transform each realization** to original units, with documented tails.
7. **Average within each SMU in original units:**

```
z_SMU(u) = Σ_i v_i z(u_i) / Σ_i v_i
```

   For equal sub-cells this is the arithmetic mean. Use volume weighting for partial blocks at topography, contacts or property boundaries; use mass weighting if density varies.

8. **Validate at SMU support:** block histogram, block variance, block E-type versus block kriging, swath plots, grade–tonnage, tonnes and metal reconciliation.
9. **Apply the cut-off at SMU support**, then aggregate SMUs to reporting blocks. Do not apply a cut-off to a larger reporting block and call the result selectivity.
10. **Document** the support ladder, discretisation, averaging rule and validation at both supports.

### Variance and change of support

Averaging is a change of support. The block variance is the average of the point covariances within the block:

```
Var(Z_SMU) = (1/n²) Σ_i Σ_j Cov(Z_i, Z_j)
```

It is smaller than the point variance, and the reduction increases with block size. Averaged realizations reproduce this reduction automatically; a block model built by kriging does not unless block covariances are used.

### Fine-then-average versus direct block simulation

Direct block simulation simulates at SMU support using block covariances and block conditional distributions. It is a valid alternative when only block-scale uncertainty is needed, but:

- it does not reproduce point-scale data or short-scale variability;
- it requires a change-of-support model and block variograms;
- it cannot be checked against the point data in the same way;
- it is not a substitute for fine simulation when selectivity and grade control matter.

For recoverable reserves, simulate at fine support, validate there, then average each realization to the SMU. This preserves the point-scale structure and produces a correct SMU distribution.

### Pitfalls

- averaging normal scores or log-ratios instead of original units;
- averaging nonlinear variables such as recovery or ratios; average the additive metal or mass, then derive the ratio;
- an SMU that is not an integer multiple of the simulation grid;
- a variogram inferred at one support and used at another;
- partial blocks averaged without volume weighting;
- validating only at simulation support and assuming the SMU model is correct;
- applying the cut-off at the reporting block rather than the SMU.

## Sequential Gaussian simulation (SGS)

### Algorithm

1. **Transform** the data to normal scores and model the variogram.
2. **Define the grid** at the data scale and discretise the SMU. The grid spacing is not the SMU or block size; simulate finely enough that an integer number of nodes fills the smallest SMU of interest (for example 5 × 5 × 2).
3. **Choose a random path** through all grid nodes.
4. **At each node:**
   - find the nearby original data and previously simulated nodes;
   - simple kriging (zero mean in Gaussian units) gives the conditional mean and variance;
   - draw a value from the Gaussian distribution `N(mean, variance)`;
   - add the simulated value to the conditioning set.
5. **Proceed** along the random path until every node is simulated.
6. **Back-transform** the realization.
7. **Repeat** with a new random path and seed for each realization.

### Practical settings

- **Kriging type:** simple kriging with a zero mean is standard in Gaussian units. Ordinary kriging can be used, but it imposes a locally estimated mean and complicates the Gaussian framework.
- **Search neighbourhood:** local search with a limited number of data. Too few conditioning data weaken variogram reproduction; too many increase runtime and may over-smooth.
- **Multiple-grid search:** searching progressively finer grids can improve variogram reproduction at short lags; check the result.
- **Markov screening:** SGS conditions on a limited neighbourhood and assumes the screened data carry no additional information. This is an approximation; variogram reproduction is not guaranteed at all lags.
- **Number of realizations:** aim for 100. If runtime or storage is prohibitive, 50, 30 or 20 can be used; check convergence of the statistics that drive the decision, because fewer realizations increase Monte Carlo noise in the tails and quantiles. Plot every realization that is generated.
- **Random path:** a new path for each realization avoids systematic artefacts.

### Unconditional SGS

Unconditional SGS uses the same sequential algorithm but has no original conditioning data. Each node is drawn from the marginal Gaussian distribution conditioned only on previously simulated nodes. It is useful for testing, training images and unconditional uncertainty, but it does not honour the data.

### Limitations

- Requires a Gaussian transform and a valid variogram.
- The Gaussian model has maximum entropy; it may not reproduce connectivity of extreme values or complex geological patterns.
- Variogram reproduction depends on the search and screening assumptions.
- Back-transformation is nonlinear and tail-sensitive.
- Conditioning is at simulation support; block values require averaging or a change-of-support method; see **Support** above.

## Turning bands simulation (TBS)

### Principle

TBS reduces a multidimensional simulation to a series of one-dimensional simulations along lines. A realization is the sum of the line processes projected onto the location:

```
Y(x) = (1/√n) · Σ_{k=1}^{n} X_k(⟨x, e_k⟩)
```

where `e_k` are directions on the unit sphere and `X_k` are independent one-dimensional processes with the line covariance corresponding to the target covariance.

### Algorithm

1. Choose `n` directions `e_1…e_n` on the unit sphere.
2. Generate independent one-dimensional standard processes `X_k` with the required line covariances.
3. For every location, project it onto each line and evaluate the line process.
4. Average the projected values with `1/√n`.

### Directions and line covariance

- **2-D:** directions can be placed regularly around the circle; this works well.
- **3-D:** regular placement is limited (the 15 directions of a regular icosahedron are a classical choice). Random directions on the sphere are simple but converge slowly. Quasi-random sequences with low discrepancy (for example Freulon's algorithm) fill the sphere more evenly.
- The one-dimensional covariance is derived from the target multidimensional covariance. For isotropic models, all lines share the same 1-D covariance; closed forms exist for spherical and exponential models.
- Line processes can be generated by moving averages, dilution, tessellation or spectral methods.

### Number of lines

There is no universal number. The required number depends on the covariance, the linear combination of interest and the desired precision. Published examples range from about 100 to several hundred lines for common models; a linear combination such as `Y(x) − Y(x+h) + Y(x+2h)` may need several hundred. Too few lines produce banding and anisotropy artefacts. Test convergence rather than using a default.

### Advantages and limitations

Advantages:

- fast for large 3-D grids;
- memory-efficient;
- flexible: any valid 1-D covariance can be used;
- naturally generates unconditional realizations.

Limitations:

- line artefacts if too few directions are used;
- the line covariance must be derived correctly;
- conditioning is not built in (see below);
- anisotropy and nested structures require care;
- multivariate simulation requires a factor decomposition of the LMC.

### Conditioning TBS realizations

TBS generates unconditional realizations. Condition them with the standard Gaussian residual method:

```
Y_cs(x) = Y_k(x) + Y_s(x) − Y_ks(x)
```

where:

- `Y_k(x)` is the kriging estimate from the conditioning data;
- `Y_s(x)` is an unconditional simulation;
- `Y_ks(x)` is the kriging of the simulated values at the conditioning locations.

At a data location, `Y_cs` returns the data value. Far beyond the data, `Y_k` and `Y_ks` tend to zero, so the result tends to the unconditional simulation. This is the classical conditioning algorithm described by Lantuéjoul.

An alternative is to simulate the residual field and add the kriging estimate, but the residual must be generated with the correct conditional covariance; the formula above is the standard exact Gaussian construction.

## Other simulation algorithms

| Method | Idea | When used |
| --- | --- | --- |
| **SGS** | Sequential Gaussian conditional distributions | General continuous variables; simple and flexible |
| **TBS** | Sum of 1-D line processes | Large 3-D unconditional grids; fast |
| **LU decomposition** | Decompose the covariance matrix; multiply by normal deviates | Small grids or block ccdf's; many realizations |
| **Spectral** | Sum of cosine functions with random phases | Large grids; stationary covariance |
| **Dilution / tessellation** | Moving averages or random tessellations | Special covariance models |
| **Direct sequential (DSS)** | Sequential simulation without normal-score transform | Original-unit variogram; histogram control is harder |
| **Sequential indicator (SIS)** | Sequential simulation of indicators | Categorical or highly skewed variables |
| **P-field** | Correlated probability field applied to local CDFs | Fast simulation when local distributions are known |

This skill focuses on SGS and TBS; use the others when the variable, support or data justify them.

## Multivariate simulation with the LMC

For two or more correlated variables, simulation must reproduce the direct and cross variograms. The usual model is the **linear model of coregionalization (LMC)**:

```
γ_ij(h) = Σ_{l=0}^{L} b_ij^l · g_l(h),     i, j = 1…K
```

where `g_l` are permissible variogram structures and each coefficient matrix `B_l = [b_ij^l]` is positive semi-definite. See **Variography** for fitting and validation.

### Full Gaussian cosimulation

1. Transform each variable to normal scores within the domain.
2. Fit the LMC in Gaussian space.
3. Choose a random path through the grid.
4. At each node, cokriging (simple cokriging with zero means) uses:
   - original data of all variables;
   - previously simulated values of all variables.
5. Draw a vector from the multivariate Gaussian conditional distribution.
6. Add the simulated vector to the conditioning set and continue.
7. Back-transform each variable.

This is the direct analogue of SGS for multiple variables. It is conceptually clean but requires a valid LMC and cokriging at every node, which is demanding in data and computation.

### Collocated cosimulation

When the secondary variable is dense and smooth, collocated cokriging is a practical shortcut:

```
C_ZY(h) = B · C_Z(h),     B = (σ_Z/σ_Y) · ρ_ZY(0)
```

Only the collocated secondary datum is used at each node. This avoids fitting a full LMC and cross-variograms, at the cost of ignoring nearby secondary data. It is widely used in simulation because the Markov model is simple and the secondary data are often exhaustive.

### Hierarchical simulation

Simulate variables in a defined order, conditioning each variable on the previously simulated variables. For example, simulate the primary, then the secondary conditioned to the primary, or simulate a categorical variable first and continuous grades within each category.

This allows full cokriging, collocated cokriging or the Markov-Bayes approximation at each step. The hierarchy must reflect the geological dependence, not convenience.

### Decorrelation / stepwise conditional transform

A different approach is to transform the correlated variables into independent variables, simulate each independently, then back-transform. The stepwise conditional transform is the common method: each variable is transformed conditional on the previously transformed variables, producing uncorrelated (and, under the Gaussian model, independent) variables.

Benefits: no cokriging or LMC is required after the transform, and complex multivariate relationships can be handled. Costs: the transform is data-hungry, sensitive to outliers and class definition, and can produce artefacts. The detailed decorrelation workflow is covered separately.

### Multivariate TBS

For TBS, factorise each LMC coefficient matrix `B_l = A_l A_lᵀ`. Simulate independent factors with covariance `g_l`, then combine:

```
Y_i(x) = Σ_l Σ_j a_ij^l · Y_{l,j}(x)
```

This reproduces the LMC by construction. Each factor is an independent unconditional simulation; conditioning is applied afterwards with the kriging residual method, variable by variable.

### Multivariate validation

Check:

- direct and cross variograms of the realizations against the LMC;
- histograms and correlation coefficients;
- crossplots of simulated variables against the data;
- honouring of all conditioning data;
- positive definiteness of every LMC coefficient matrix.

## Workflow

1. **Define the objective.** Local uncertainty, global uncertainty, risk, recoverable reserves, grade control study, or method testing.
2. **Define domains and the support ladder.** Record the data/composite support, simulation support, SMU support and reporting support. Simulate within stationary domains at the data scale; define the SMU and reporting block before the grid.
3. **Transform** each variable to normal scores; validate the transform.
4. **Model the variogram** (univariate) or the LMC (multivariate) in Gaussian space, at simulation support.
5. **Choose the algorithm:** SGS for general conditional work; TBS for large unconditional grids or as the unconditional engine for conditioning; other methods when justified.
6. **Set the grid, search, number of conditioning data and random path.** Use an integer number of nodes per SMU.
7. **Generate realizations**; aim for 100, or a documented reduction to 50/30/20; use different seeds/paths.
8. **Condition** (built into SGS; kriging residual method for TBS).
9. **Back-transform** each realization with documented tails.
10. **Upscale** each realization to SMU support by volume- or mass-weighted averaging in original units.
11. **Validate** at simulation support (histogram, variogram, conditioning, cross-variograms, E-type) and again at SMU support (block histogram, variance reduction, block kriging, grade–tonnage).
12. **Post-process** for the objective: E-type, quantiles, probability maps, grade–tonnage, risk. Apply the cut-off at SMU support.
13. **Document** everything, including both supports and the averaging rule.

## QC checklist

- [ ] Domains and support are defined; simulation is not pooled across domains.
- [ ] The support ladder is documented: data, simulation, SMU and reporting support.
- [ ] The Gaussian transform is valid and the normal-score histogram is acceptable.
- [ ] The variogram or LMC is fitted in Gaussian space and is positive definite.
- [ ] The grid is fine enough for the smallest SMU or block of interest, and an integer number of nodes fills the SMU.
- [ ] SGS search and conditioning data are adequate; multiple-grid search considered.
- [ ] TBS uses enough lines and checks for banding.
- [ ] Conditional realizations honour the data at data locations.
- [ ] Histograms and direct/cross variograms are reproduced within ergodic fluctuations.
- [ ] Back-transformation uses documented tails.
- [ ] Multiple realizations are generated and their statistics have converged.
- [ ] E-type, quantiles and probability maps are validated against kriging and data.
- [ ] Multivariate realizations reproduce correlations and cross-variograms.
- [ ] Realizations are averaged to the SMU in original units, with documented weights.
- [ ] Block histogram, variance reduction and block kriging comparison are checked.
- [ ] Cut-off and grade–tonnage are applied at SMU support, not at the reporting block.
- [ ] Nonlinear variables are derived after averaging, not averaged directly.
- [ ] The number of realizations and ranking method are documented.
- [ ] Results are compared with an alternative model or production where possible.

## Red flags and stop conditions

Revisit the simulation when:

- the normal-score transform is poor or the variogram is unstable;
- the variogram is not reproduced (too few data, wrong search, screening assumption);
- TBS shows banding or directional artefacts;
- conditioning data are not honoured;
- the back-transformed histogram or mean is wrong;
- the LMC coefficient matrices are not positive definite;
- cosimulation uses a secondary variable that adds no information;
- realizations are treated as equally likely without checking the statistics;
- only one realization is used for a risk conclusion;
- the simulation grid is coarser than the SMU;
- the variogram support and the simulation support differ;
- the SMU is not an integer multiple of the simulation grid;
- realizations are averaged in Gaussian or log-ratio units;
- partial blocks are averaged without volume weighting;
- validation stops at simulation support and the SMU model is assumed correct;
- the cut-off is applied at the reporting block rather than the SMU;
- results are not validated against kriging, data or production.

## Reporting

Record:

- objective and domain;
- variables and the support ladder (data, simulation, SMU, reporting);
- SMU dimensions and node discretisation;
- Gaussian transform and tail model;
- variogram or LMC, including coefficient matrices and positive-definiteness checks;
- algorithm (SGS, TBS, other), grid, search, conditioning data, random path;
- number of realizations and seeds;
- conditioning method for TBS;
- back-transformation;
- upscaling method and averaging weights;
- validation at simulation support and at SMU support;
- post-processing and ranking;
- software, date and author.

## Related skills

Simulation depends on **Gaussian Transformation**, **Variography** and **Stationarity**. **Kriging** provides the conditioning estimator and the localizing variable. **Localization** converts probabilistic realizations into a single model, and **Uniform Conditioning** is an alternative recoverable-reserve method. Realizations must be checked before use, including at simulation and SMU support; see **Simulation Validation**. MIK and MGK are the main non-simulation alternatives for local distributions. Linear decorrelation for multivariate simulation is covered by **PCA and MAF**. For complex nonlinear multivariate dependence, see **PPMT**. Simulation with a trend is covered by **Detrending**. Categorical simulation with truncated Gaussian methods is covered by **Truncated Gaussian Simulation**. SIS is covered by **Sequential Indicator Simulation**. Multivariate simulation with heterotopic data requires **Multivariate Data Imputation**. Simulation of compositions is covered by **Compositional Data**. The choice between deterministic and probabilistic workflows, and between classical and decorrelation-based multivariate simulation, is covered by **Resource Estimation Workflows**.

## References

- Lantuéjoul, C. (2002). *Geostatistical Simulation: Models and Algorithms*. Springer.
- Rossi, M.E. and Deutsch, C.V. (2014). *Mineral Resource Estimation*. Springer, Chapter 10.
- Goovaerts, P. (1997). *Geostatistics for Natural Resources Evaluation*. Oxford University Press.
- Journel, A.G. and Huijbregts, C.J. (1978). *Mining Geostatistics*. Academic Press.
- Deutsch, C.V. and Journel, A.G. (1998). *GSLIB: Geostatistical Software Library and User's Guide*. Oxford University Press.
- Verly, G. (1993). Sequential Gaussian cosimulation: a simulation method integrating several types of information. In *Geostatistics Troia '92*.
- Leuangthong, O. and Deutsch, C.V. (2003). Stepwise conditional transformation for simulation of multiple variables. *Mathematical Geology*, 35(2), 155–173.
