---
name: Stationarity
description: Make and document the decision of stationarity for geostatistical modelling: define estimation domains, choose strict, second-order, intrinsic or local stationarity, assess hard/soft contacts and trends, and avoid mixing incompatible populations.
---

# The Decision of Stationarity

Stationarity is the assumption that the statistical behaviour of a variable is homogeneous enough over a region that samples from that region can be treated as repeated observations of the same random function. It is what makes statistical inference possible: without repetition there is no probability, and without probability there is no uncertainty model.

The central point: **stationarity is a decision, not a test.** It cannot be proven from the data. You choose domains, judge how much homogeneity is defensible, and document the evidence. The quality of that decision controls the reliability of everything downstream — variograms, kriging, simulation, classification and reserves.

## Two parts of the decision

1. **Choose the domains.** Divide the site into spatial subsets that belong together geologically. Abrupt changes in the variable are captured by domain boundaries. This is the first and most important aspect.
2. **Decide the homogeneity within each domain.** Even inside a geologically coherent domain there may be gradational variation, trends or location dependence. Decide what is assumed constant, what is modelled, and over what distance.

## Operating principles

- **Never report that the data "are stationary."** Report the assumption: the domain, the type of stationarity, the spatial scope, and the evidence.
- **Domain first, statistics second.** Do not pool data across a geological contact just to increase sample count.
- **Both too-small and too-large domains are wrong.** Too small gives complex boundaries and too few data; too large mixes different populations and geological controls.
- **Aim for small within-domain variability and large between-domain variability.** Use histograms, statistics, multivariate clustering and variograms to check.
- **State the scope.** Global stationarity over a whole deposit is a much stronger claim than local stationarity inside a search neighbourhood.
- **Test sensitivity.** If a different defensible domain or trend decision changes the estimate materially, say so.

## Domain selection

Estimation domains should follow the geology that controls the variable: lithology, alteration, mineralisation style, structure, stratigraphy or facies. The conceptual geological model — depositional, diagenetic, structural — defines the volumes that should be kept together.

Examples of the reasoning:

- In a volcanogenic massive sulphide system, the stockwork zone can have a gradational contact with the massive sulphide zone and influence grade continuity across both; the massive sulphide zone itself may carry strong mineral zonation from high to low grade.
- In a reservoir analog, intercalated sandstone and shale with sharp contacts mean the choice of layering and facies controls the continuity of porosity and permeability.

Practical checks:

| Check | What it tells you |
| --- | --- |
| Within-domain histogram | Should be reasonably unimodal and not a mixture of populations |
| Between-domain histograms | Should differ; if identical, question whether the split is real |
| Within-domain variogram | Should be consistent across the domain |
| Between-domain variograms | May differ in nugget, sill or range, supporting separate domains |
| Multivariate clustering | Helps define domains when several variables must agree |
| Contact plots | Grades on either side show whether the contact is sharp or gradational |

Domain boundaries away from data need a boundary model: surfaces or closed 3-D volumes built from sections, implicit modelling or geostatistical methods, using all available drilling, mapping and geophysics. Reliability depends on the amount, quality and source of the information.

Other considerations:

- **Hierarchy.** Define large-scale domains first, then subdivide. Different controls may operate at different scales.
- **Post-depositional events.** Folding, faulting and erosion can repeat, offset or remove domains.
- **Boundary uncertainty.** It increases away from data, especially when the scale of variability is smaller than the drill spacing. If the uncertainty is material, consider stochastic boundary realisations.
- **Large areas.** When domains are modelled stochastically over a large area, make separate stationarity decisions among the resulting regions.

## Types of stationarity

Let `Z(u)` be the random function over domain `A`, with `u` a location and `h` a lag vector.

| Type | Assumption | Typical use |
| --- | --- | --- |
| **Strict (strong)** | All finite-dimensional distributions are invariant under translation: `F(u₁,…,u_K) = F(u₁+h,…,u_K+h)` | Rarely required; stationary Gaussian models satisfy it because mean and covariance determine the distributions |
| **First-order** | Only the mean is invariant: `E{Z(u)} = m` for all `u ∈ A` | A minimal assumption; not sufficient for covariance-based methods on its own |
| **Second-order (weak, wide-sense)** | Constant mean, finite variance, and covariance depends only on the lag: `E{Z(u)} = m`, `C(0) = σ²`, `C(h) = E{Z(u+h)·Z(u)} − m²` | The usual "stationary random function"; common with Simple Kriging and covariance-based simulation |
| **Intrinsic** | Increments have zero mean and variance depending only on the lag: `E{Z(u+h) − Z(u)} = 0`, `Var{Z(u+h) − Z(u)} = 2γ(h)` | Variogram-based methods; does **not** require a finite point variance. Second-order implies intrinsic, but not the converse |
| **Quasi / local** | Stationarity is accepted only within a limited extent `b`, typically a search neighbourhood (`|h| ≤ b`) | The common decision for Ordinary Kriging and locally varying anisotropy |

Notes:

- **Simple Kriging** needs a specified mean and a valid covariance model; strict stationarity is not required.
- **Ordinary Kriging** is commonly applied within a neighbourhood under a local stationarity decision, because the mean is unknown but assumed locally constant.
- **Intrinsic random functions of order k (IRF-k)** generalise the idea by taking increments of higher order when the variable itself is not stationary.
- **Multivariate settings** require joint stationarity for the one- and two-point moments; the same hierarchy applies.

## Matching the assumption to the method

| Situation / method | Reasonable stationarity decision |
| --- | --- |
| Simple Kriging with a known mean | Second-order; provide a valid covariance |
| Ordinary Kriging | Local stationarity within the search neighbourhood |
| Variogram-based estimation with no finite variance | Intrinsic |
| Gaussian simulation | Stationary Gaussian (mean and covariance define the model) |
| Strong trend in the mean | First-order non-stationarity; model the trend explicitly or detrend and model residuals |
| Categorical variables / facies | Almost always non-stationary; model a trend in the proportions |
| Multiple-point statistics | Patterns from the training image are usually assumed stationary; use pattern- or location-based alternatives when they are not |

## Contacts: hard versus soft

After defining domains, assess the nature of each contact before deciding whether data may cross it.

- **Hard contact** — an abrupt grade change across the boundary. Do not share data across it.
- **Soft (gradational) contact** — similar grades and continuity across the boundary. Data sharing may be appropriate.

How to assess:

1. Plot grades on both sides of the contact against distance from the contact.
2. Look for an abrupt jump (hard) versus a gradual transition (soft).
3. Check the covariance across the boundary; significant covariance suggests a soft contact.

Ways to handle soft contacts:

- Share data across the contact in estimation.
- Use a model of coregionalisation and cokriging with data from multiple domains.
- Use a mixing model for transitional zones.

Treating a soft contact as hard discards useful information; treating a hard contact as soft smears distinct populations. Either error biases the estimate.

## Trends

A trend is a large-scale, deterministic tendency in the variable — for example mineral zoning. It implies at least first-order non-stationarity: the mean varies across the domain.

- Identify trends visually and support them with geological evidence. Do not invent a trend to fit a few points.
- Either model the trend explicitly and estimate within it, or remove the trend and treat the residuals as stationary.
- Simple residual modelling is rarely appropriate in modern practice; use a proper trend model and consider a stepwise conditional transform when the variable has complex constraints.
- Categorical variables can also have trends in their proportions; model them rather than assuming constant proportions.

A trend left in the data inflates the variogram range and can masquerade as continuity. A trend over-modelled can absorb real geological signal. Treat the choice as a geological decision, not a curve-fitting exercise.

## Workflow

1. **Build the conceptual geological model.** Establish the controls on the variable before looking at statistics.
2. **Propose domains** from geology: lithology, alteration, structure, stratigraphy, facies or mineralisation style.
3. **Check the domains statistically.** Within-domain histograms and variograms should be coherent; between-domain distributions and continuity should differ. Use clustering for multivariate cases.
4. **Check contacts.** Classify each as hard or soft using grade plots and covariance. Record the data-sharing rule.
5. **Look for trends** and decide whether to model them explicitly or detrend.
6. **Choose the stationarity type and scope** that match the method and the evidence: strict, first-order, second-order, intrinsic or local.
7. **Build or audit the boundary model.** Confirm it is supported by the available data and that boundary uncertainty is acceptable.
8. **Test sensitivity.** Compare statistics and estimates under at least one alternative defensible domain or trend decision.
9. **Record the decision** and hand it to the estimation step.

## QC checklist

- [ ] Every domain has a geological justification, not only a wireframe.
- [ ] Within-domain histograms are not obvious mixtures of populations.
- [ ] Between-domain distributions or variograms differ enough to justify separation.
- [ ] Each domain has enough data for the planned variography and estimation.
- [ ] Contacts are classified hard or soft, with the evidence recorded.
- [ ] Data-sharing across soft contacts is explicit, not accidental.
- [ ] Trends are identified, geologically supported, and either modelled or removed.
- [ ] The stationarity type and spatial scope are stated.
- [ ] The assumption matches the estimator (for example, local stationarity for OK).
- [ ] Boundary uncertainty is assessed where data are sparse.
- [ ] Sensitivity to the domain/trend decision has been tested.
- [ ] The decision is documented and attributable to a reviewer.

## Red flags and stop conditions

Escalate or revisit the decision when:

- domains are defined only by software defaults or wireframes with no geological or statistical support;
- a "domain" contains a bimodal histogram or a variogram that changes shape across it;
- two domains have indistinguishable distributions and their separation cannot be justified;
- a domain has too few samples for a stable variogram;
- a visible trend is being ignored, or a trend is being fitted without geological evidence;
- a hard contact is being crossed by data, or a soft contact is being treated as impermeable;
- stationarity is claimed globally over an area with clear zoning;
- categorical proportions are assumed constant when they vary spatially;
- boundary position is highly uncertain and no stochastic treatment is considered;
- the stationarity assumption is not recorded anywhere.

## Decision record

Record at least:

- domain name and definition, with the geological evidence;
- statistical evidence (histograms, variogram consistency, between-domain differences);
- stationarity type and spatial scope (global or search-neighbourhood `b`);
- contact type for each boundary and the data-sharing rule;
- trend treatment (none, explicit model, detrended residuals);
- method implications (SK, OK, intrinsic kriging, simulation, MPS);
- sensitivity tests performed and their results;
- author, reviewer and date.

This record is what lets a reviewer judge whether the estimate rests on a defensible assumption.

## Related skills

The domain and stationarity decisions recorded here are the inputs to **Variography** (continuity within domains) and **Kriging** (estimation within domains). For second-order non-stationarity in continuity, see **Locally Varying Anisotropy**. Gaussian-based methods transform data within these domains; see **Gaussian Transformation**. Large-scale trends that violate stationarity are covered by **Detrending**. How the domain decision sequences into the rest of a study is covered by **Resource Estimation Workflows**.

## Reference

Dias, P.M. and Deutsch, C.V. (2022). The Decision of Stationarity. In J.L. Deutsch (Ed.), *Geostatistics Lessons*. https://geostatisticslessons.com/lessons/stationarity

*Geostatistics Lessons* is an educational resource, not a peer-reviewed journal. Use the lesson for the concepts and decision framework; confirm project-specific choices against the geological model and reporting code.
