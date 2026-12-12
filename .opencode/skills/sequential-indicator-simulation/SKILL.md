---
name: Sequential Indicator Simulation
description: Simulate categorical variables with SIS; encode indicators, model indicator variograms, krige local probabilities with SK/OK/LVM, draw sequential realizations, clean images, integrate secondary data and validate facies models.
---

# Sequential Indicator Simulation (SIS)

Sequential indicator simulation (SIS) is a variogram-based categorical simulation method. It is appropriate when there is no clear geological body geometry and the spatial continuity of the categories is well described by variograms — for example, highly diagenetically altered facies or rock types with complex, gradational transitions.

SIS generates equiprobable realizations that honour the conditioning data and reproduce the univariate and two-point statistics. Unlike kriging, which smooths, SIS preserves variability and is used when heterogeneity and uncertainty matter.

Categorical models usually come first and define the stationary domains for continuous variables; their uncertainty propagates downstream.

## Indicators and proportions

For `K` mutually exclusive categories:

```
i(u; k) = 1 if category k prevails at u, else 0
```

The category proportion is the mean of its indicator. With normalized declustering weights `w_j`:

```
p_k = Σ_j w_j · i(u_j; k)
```

The indicator variance follows from the proportion:

```
Var{i(u; k)} = p_k (1 − p_k)
```

Indicator variograms:

```
γ_k(h) = 1/(2N(h)) · Σ [i(u; k) − i(u + h; k)]²
```

Key properties:

- indicator variograms typically have **linear behaviour at the origin**; spherical and exponential models are appropriate;
- the Gaussian model's quadratic behaviour at the origin is **not appropriate** for non-constant indicators;
- the nugget effect should normally be **zero**, because facies intervals should be large relative to the block or discretization size; a nugget usually indicates that the discretization is too coarse relative to the categorical units;
- the indicators of different categories are coregionalized in the same space; the variograms are not independent. There is no simple general consistency check, but fitting all of them carefully reduces problems.

With sparse data, stable horizontal variograms may be unavailable. Options include:

- use analog or conceptual geological models;
- infer the horizontal range from a vertical variogram and a horizontal/vertical anisotropy ratio;
- use seismic or other dense secondary information to constrain ranges;
- use a nearby reference image where appropriate.

Always justify the variogram against a site-specific geological conceptual model.

## Indicator kriging

SIS needs a local probability for each category at each node. Indicator kriging supplies it. The three most relevant options are:

### Stationary simple kriging (SK)

```
i*_SK(u; k) − p_k = Σ_α λ_α^SK(u; k) · [i(u_α; k) − p_k]
```

Uses the declustered global proportion and assumes stationary indicator statistics.

### Ordinary kriging (OK)

```
i*_OK(u; k) = Σ_α λ_α^OK(u; k) · i(u_α; k)
```

The weights sum to one, so the global mean receives no weight; the data control the estimate. More resilient to local departures from stationarity.

### Non-stationary simple kriging with a locally varying mean (LVM)

```
i*_LVM(u; k) − p_k(u) = Σ_α λ_α^SK(u; k) · [i(u_α; k) − p_k(u_α)]
```

The kriging weights are those of SK, but the mean varies locally. A trend model or secondary data provides the local probabilities `p_k(u)`.

### Negative estimates

Kriging can produce negative indicator estimates when negative weights are applied to screened data. Negative weights can improve local extrapolation, but negative probabilities are invalid.

A common correction:

1. reset negative estimates to zero;
2. rescale all category probabilities so they sum to one.

Document the correction; it affects the local distribution.

## The SIS algorithm

1. Encode the conditioning data as indicators.
2. Define a random path through all grid nodes.
3. At each node:
   - find the nearby original data and previously simulated nodes;
   - indicator kriging gives a probability for each category;
   - correct negative values and normalize;
   - build the cumulative distribution;
   - draw a uniform random number between 0 and 1 and select the category.
4. Add the simulated category to the conditioning set.
5. Continue along the random path until every node is simulated.
6. Repeat with a new random path and random numbers for each realization.

The search neighbourhood limits the conditioning data for efficiency. A random path avoids systematic artefacts. Different random numbers produce different realizations.

## Image cleaning

SIS realizations can show excessive short-scale variation or noise. Cleaning methods include:

- **MAPS** (maximum a posteriori selection): replace a simulated category with the most probable category in a local neighbourhood;
- **dilation and erosion** of the categorical image.

Cleaning should improve realism without destroying the data honouring or the target statistics. Check the variograms and proportions after cleaning; do not use cleaning to hide a variogram or search problem.

## Secondary data and locally varying proportions

Sparse data leave large uncertainty away from conditioning locations. Secondary information can reduce it:

- seismic acoustic impedance;
- conceptual geological proportion maps;
- architectural element or depositional environment maps.

Workflow:

1. calibrate the secondary variable against the categories at data locations;
2. build local proportion maps for each category;
3. use them as the locally varying mean in LVM;
4. simulate with SIS.

A common calibration is a piecewise linear function relating acoustic impedance to the conditional expectation of each facies proportion. This requires enough data to be representative. Bayes' theorem applied to the secondary data is an alternative.

Edit the proportion maps with geological understanding of the depositional geometry; do not let the secondary data create geologically implausible proportions.

## Worked example

A synthetic 2D braided fluvial model with three facies:

- coarse sand in high-energy channels;
- medium-to-fine sand in bar forms;
- shale on floodplains.

Fifteen conditioning data were used, with variograms inferred from a reference image because the data were too sparse. Exponential, anisotropic variograms with no nugget were used. Two hundred realizations were generated with SK, OK and LVM.

Results:

| Method | Accuracy | Average entropy |
| --- | --- | --- |
| SK | 0.46 | 0.98 |
| OK | 0.50 | 0.75 |
| LVM with seismic-derived proportions | 0.59 | 0.67 |

Accuracy is the proportion of nodes matching the reference image. Entropy:

```
H = − Σ_k p_k ln(p_k) ≥ 0
```

with `0 ln 0 = 0`.

The example shows that secondary data used through LVM reduced uncertainty and increased accuracy. It also shows that entropy and accuracy measure different things: lower entropy means sharper probabilities, not automatically a more accurate model.

## Strengths and limitations

Strengths:

- simple to implement and available in most software;
- conditions directly to categorical data;
- reproduces proportions and indicator variograms;
- handles complex, gradational facies transitions;
- integrates secondary data through LVM.

Limitations:

- two-point variograms cannot reproduce complex curvilinear geometries such as channels;
- indicator formalism can have difficulty honouring all model parameters and indicator correlograms;
- realizations can show excessive short-scale variability;
- sparse data make variograms and proportions uncertain;
- secondary data calibration can be demanding.

Alternatives:

- **Truncated Gaussian / pluri-Gaussian** — smoother images, stronger control on transitions and proportions;
- **Object modelling** — better for channels and shapes with well-defined geometry;
- **Multiple-point statistics** — better for complex structures learned from a training image.

No method is universally best. Choose based on the geological setting and the spatial characteristics of the categories.

## Workflow

1. Define categories, domain and stationarity.
2. Encode indicators; compute declustered proportions.
3. Compute and model indicator variograms; check linear origin, zero nugget and consistency across categories.
4. Choose the kriging option:
   - SK for stationary proportions;
   - OK for local departures from stationarity;
   - LVM when secondary data or trend maps provide local proportions.
5. Build and calibrate secondary-data proportion maps if using LVM.
6. Run SIS with a random path and search neighbourhood.
7. Apply image cleaning if the realizations are too noisy.
8. Generate multiple realizations.
9. Validate proportions, indicator variograms, transition probabilities, data honouring, entropy and accuracy.
10. Compare with TGS, object models, MPS or a reference model where possible.
11. Document.

## QC checklist

- [ ] Categories are mutually exclusive and exhaustive.
- [ ] Declustering weights are used for proportions.
- [ ] Indicator variograms are modeled with linear origin and no nugget (or the nugget is justified).
- [ ] Indicator variograms are consistent across categories.
- [ ] Sparse-data variograms are supported by analogs, vertical variograms or secondary data.
- [ ] The kriging option matches the stationarity decision.
- [ ] Negative indicator estimates are corrected and normalized.
- [ ] The search neighbourhood is adequate.
- [ ] Realizations honour the conditioning data.
- [ ] Proportions and indicator variograms are reproduced.
- [ ] Transition probabilities and contacts are plausible.
- [ ] Image cleaning improves realism without distorting statistics.
- [ ] Secondary data are calibrated and the proportion maps are geologically edited.
- [ ] Entropy and accuracy are both evaluated; they are not confused.
- [ ] Alternative methods were considered.

## Red flags and stop conditions

Revisit the model when:

- variograms are fitted from too few data without analog support;
- the indicator nugget is large because the discretization is coarse;
- indicator variograms are mutually inconsistent;
- negative probabilities are left uncorrected;
- LVM uses uncalibrated or geologically implausible proportion maps;
- realizations are extremely noisy and cleaning is hiding the cause;
- SIS is used for curvilinear channel geometry that needs object or MPS modelling;
- proportions or variograms are not reproduced;
- only one realization is inspected;
- entropy is presented as accuracy;
- no comparison with an alternative facies modelling method exists.

## Reporting

Record:

- categories, domain and stationarity;
- indicator encoding, declustering weights and proportions;
- indicator variograms and models, including nugget and anisotropy;
- kriging option and search;
- negative-probability correction;
- secondary data, calibration and proportion maps;
- number of realizations and random path;
- image cleaning method;
- validation of proportions, variograms, transition probabilities, entropy and accuracy;
- comparison with alternatives;
- software, date and author.

## Related skills

SIS is a categorical simulation method complementary to **Truncated Gaussian Simulation**. It uses **Variography** for indicator variograms and **Detrending** for proportion trends. The general simulation framework is in **Conditional Simulation**, and the final checks are in **Simulation Validation**. The place of categorical simulation in deterministic and probabilistic workflows is covered by **Resource Estimation Workflows**.

## References

- Mizuno, T.A. and Deutsch, C.V. (2022). Sequential Indicator Simulation (SIS). In J.L. Deutsch (Ed.), *Geostatistics Lessons*. https://geostatisticslessons.com/lessons/sequentialindicatorsim
- Alabert, F. (1987). *Stochastic Imaging of Spatial Distributions Using Hard and Soft Information*. MSc thesis, Stanford University.
- Deutsch, C.V. (2006). A sequential indicator simulation program for categorical variables with point and block data: BlockSIS. *Computers & Geosciences*, 32(10), 1669–1681.
- Deutsch, C.V. (1998). Cleaning categorical variable (lithofacies) realizations with maximum a-posteriori selection. *Computers & Geosciences*, 24(6), 551–562.
- Journel, A.G. and Deutsch, C.V. (1993). Entropy and spatial disorder. *Mathematical Geology*, 25(3), 329–355.
- Emery, X. (2004). Properties and limitations of sequential indicator simulation. *Stochastic Environmental Research and Risk Assessment*, 18(6), 414–424.
