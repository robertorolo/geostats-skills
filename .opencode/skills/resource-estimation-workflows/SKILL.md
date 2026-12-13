---
name: Resource Estimation Workflows
description: Select and run end-to-end mineral resource estimation workflows: deterministic kriging or probabilistic simulation, univariate or multivariate, classical LMC cokriging/cosimulation or modern decorrelation, with optional imputation, unfolding, detrending, ratio transforms and categorical modelling.
---

# Resource Estimation Workflows

This skill is the spine that connects the individual geostatistics skills. It answers three questions before any method is chosen:

1. **Deterministic or probabilistic?** A single best estimate, or a distribution of plausible outcomes?
2. **Univariate or multivariate?** One variable, or several variables that must be jointly consistent?
3. **What happens to the categorical variable?** Is geology a fixed input, an estimated surface, or a simulated uncertainty?

The answers select a workflow. Every workflow shares the same early steps; they diverge at the transform, variography and prediction stages.

## The four axes

| Axis | Options | Consequence |
| --- | --- | --- |
| **Output** | Deterministic | One smoothed model; good for reporting and planning; no uncertainty |
| | Probabilistic | Many realizations; reproduces variability; supports risk and classification |
| **Variables** | Univariate | One grade; simple variography |
| | Multivariate | Several grades or grade + secondary; requires cross-structure |
| **Multivariate machinery** | Classical | Linear model of coregionalization (LMC), cokriging or cosimulation |
| | Modern | Decorrelation (PCA, MAF, PPMT, stepwise), independent modelling, back-transform |
| **Categorical variable** | Fixed | Domains from geology are treated as known |
| | Estimated | One categorical model from indicators or truncation |
| | Simulated | SIS, TGS/PGS or MPS realizations; domains vary between realizations |

A study can mix these. A common project uses deterministic estimation for the public report and probabilistic simulation for risk, with the same domains and variograms.

## Selecting a workflow

| Situation | Workflow |
| --- | --- |
| One grade, single best estimate, feasibility or annual report | **A. Deterministic univariate** |
| Two or a few correlated grades, single best estimate | **B. Deterministic multivariate (LMC cokriging)** |
| Many correlated variables, or LMC becomes unmanageable | **C. Deterministic multivariate (decorrelation)** |
| One grade, local or global uncertainty, risk | **D. Probabilistic univariate** |
| A few correlated variables, joint uncertainty | **E. Probabilistic multivariate (classical LMC)** |
| Many variables, nonlinear dependence, heterotopic data | **F. Probabilistic multivariate (modern decorrelation)** |
| Geology itself is uncertain | **G. Add categorical modelling** to any workflow |
| Tabular, stratiform or weathering-controlled deposit | Add **unfolding** to any workflow |

Decision rule: use the simplest workflow that answers the decision question. Do not run a 23-variable PPMT cosimulation to produce a number that ordinary kriging already answers within the required tolerance.

## Canonical eight-step framework

Rossi and Deutsch (2014, Chapter 15) summarise resource estimation in eight steps. Use this as the audit skeleton for every workflow.

1. **Specify the goals.** Define the decision, the variables, the scale and the required precision. Take a full inventory of measurements and conceptual data.
2. **Divide the volume into subsets.** Define estimation domains from geology, alteration, structure and mineralisation. Domains must be large enough for statistics and small enough for local accuracy.
3. **Decide how the mean varies within each subset.** Model trends in rock type and grade. Steps 2 and 3 together are the decision of stationarity.
4. **Infer the statistical parameters.** Proportions, representative histograms, variograms or LMC. Where data are sparse, document alternative scenarios.
5. **Estimate at unsampled locations.** Kriging, cokriging, indicators, transforms and locally varying means as required.
6. **Validate the estimated model.** Check consistency with assumptions, data, geology and method. Calibrate against a reference or production where possible.
7. **Simulate multiple realizations.** Quantify joint uncertainty in surfaces, categories and grades at the required scale.
8. **Post-process.** Combine variables, compute tonnage, grade and metal, derive distributions, sensitivities and decision support.

The detailed implementation depends on the objective. The order does not.

## Common workflow skeleton

Every workflow below is an instance of these stages. Stages marked *optional* are conditional, not automatically included.

| Stage | What is done | Status |
| --- | --- | --- |
| 0. Objective and study design | Decision, scale, tolerance, reporting standard | Required |
| 1. Data inventory and validation | Collars, surveys, assays, QC, density, recovery | Required |
| 2. Geology and domains | Lithology, alteration, structure, weathering; hard or soft contacts | Required |
| 3. Support | Compositing, length, edge effects; document the support ladder (data, simulation, SMU, reporting) | Required |
| 4. Exploratory data analysis | Histograms, scatterplots, contact analysis, declustering | Required |
| 5. Extreme grades | Capping or restriction of search | Required when outliers exist |
| 6. Imputation | Fill missing variables for multivariate methods | Optional: only heterotopic data |
| 7. Unfolding / coordinates | Flatten stratigraphy or weathering profile | Optional: tabular or profile deposits |
| 8. Detrending | Remove a large-scale trend before variography | Optional: trend present |
| 9. Categorical model | Estimate or simulate lithology, alteration or domains | Optional: fixed geology needs none |
| 10. Transform | Gaussian, ratio, log-ratio, indicator | Conditional on method |
| 11. Variography | Direct and cross variograms, LMC | Required |
| 12. Prediction | Kriging, cokriging, SGS, cosimulation at simulation support | Required |
| 13. Back-transform | Return to original units, then average realizations to SMU support | Required after transforms |
| 14. Validation | Cross-validation, swaths, reproduction at simulation and SMU support, reconciliation | Required |
| 15. Classification and reporting | Resource classes, audit trail | Required |

## Step applicability matrix

Legend: **●** required, **○** optional or method-dependent, **—** not used.

| Step | A Det-U | B Det-M | C Det-M modern | D Prob-U | E Prob-M classic | F Prob-M modern |
| --- | --- | --- | --- | --- | --- | --- |
| Imputation | — | ○ heterotopic | ○ heterotopic | — | ○ heterotopic | ● heterotopic |
| Unfolding | ○ | ○ | ○ | ○ | ○ | ○ |
| Declustering | ● | ● | ● | ● | ● | ● |
| Capping | ○ | ○ | ○ | ○ | ○ | ○ |
| Categorical model | ○ | ○ | ○ | ○ | ○ | ○ |
| Detrending | ○ | ○ | ○ | ○ | ○ | ○ |
| Gaussian transform | — | ○ | ○ | ● | ● | ● (inside PPMT) |
| Ratio / log-ratio | ○ | ○ | ○ | ○ | ○ | ○ |
| LMC | — | ● | — | — | ● | — |
| Decorrelation | — | — | ● | — | — | ● |
| Back-transform | ○ | ○ | ● | ● | ● | ● |

Two readings of the matrix matter:

- **Categorical modelling is a separate axis.** It is optional in every workflow. Estimate domains if geology is reasonably known; simulate them only when domain uncertainty affects the decision.
- **Transforms are method-driven, not fashion-driven.** Gaussian transforms are compulsory for Gaussian simulation, optional for kriging. Ratio transforms are compulsory only for genuinely compositional data.

## Workflow A — Deterministic univariate

Use when one grade or attribute needs a single best estimate at the reporting scale.

1. **Objectives and data inventory.** Define the variable, units, cut-off range, scale (SMU or block) and precision. Inventory drillholes, samples, surveys and density.
2. **Validate the database.** Check collar, survey, assay, overlap, below-detection values, duplicates and QA/QC. Do not proceed with unresolved coordinate or assay errors.
3. **Build the geological model.** Log lithology and alteration, interpret sections and plans, build wireframes or implicit surfaces. Decide hard versus soft contacts.
4. **Composite.** Choose a length that respects the minimum mining height and the shortest mineralised interval. Handle end-of-hole remnants and domain boundaries.
5. **Exploratory data analysis.** Plot histograms, probability plots, scatterplots and spatial maps by domain. Identify outliers, mixed populations and trends.
6. **Decluster.** Compute cell-declustering or polygonal weights. Use the declustered distribution for the global mean, capping decisions and change of support.
7. **Manage extreme grades.** Cap high grades by domain, or restrict their search radius. Test the effect on the global mean and the variogram.
8. **Test stationarity.** Look for a systematic trend with depth or location. If present, model it or split the domain; see *Detrending*.
9. **Choose the transform.** Ordinary kriging usually works on raw grades. Consider a Gaussian or ratio transform if the histogram is extremely skewed and the variogram is unstable; document the choice.
10. **Infer the variogram.** Compute experimental variograms in the principal directions, fit nested structures, check anisotropy and nugget. Use the variogram to set the search neighbourhood; see *Variography*.
11. **Design the search.** Test radii, minimum and maximum samples, octants and data-reduction limits. Use quantitative kriging neighbourhood analysis where available. The search is a modelling decision, not a software default.
12. **Estimate.** Ordinary kriging is the default. Use simple kriging with a known mean, or universal/kriging with external drift for a trend. Use locally varying anisotropy where continuity rotates.
13. **Validate.** Cross-validation (mean error near zero, slope near one, no conditional bias), swath plots, global mean versus declustered data, visual sections, and comparison with an independent model.
14. **Classify and report.** Assign resource classes from drillhole spacing, kriging variance or a documented scheme. Report tonnage, grade and metal by domain and class.

**Known limitations.** Kriging smooths; the histogram of estimates has less variance than the data, and the variogram of estimates is more continuous than the true grade. Kriging is optimal only for a linear loss function; geometallurgical or nonlinear value calculations can be biased. There is no measure of uncertainty.

## Workflow B — Deterministic multivariate (classical LMC cokriging)

Use when two or a few correlated variables must be estimated jointly and consistently.

1. **Complete stages 1–8** of the common skeleton.
2. **Select variables.** Keep variables that add information or are required for the decision. Drop redundant variables (correlation above about 0.95) and variables with no cross-correlation to the primary.
3. **Decide the transform for each variable.** For cokriging, raw or Gaussian units are both possible, but all variables must be treated consistently. Gaussian units simplify the LMC and the comparison with simulation.
4. **Compute direct and cross variograms.** Use the cross-variogram, cross-covariance or a consistent pseudo-cross-variogram; see *Variography*.
5. **Fit the LMC.**
   ```
   γ_ij(h) = Σ_l b_ij^l · g_l(h)
   ```
   Every coefficient matrix `B_l` must be positive semi-definite. Check eigenvalues; reject and refit otherwise.
6. **Choose the cokriging variant.** Full cokriging uses all variables at all data locations. Collocated cokriging uses only the collocated secondary value and a Markov-type cross-covariance; it is cheaper but ignores nearby secondary data.
7. **Estimate.** Cokrige the primary, or all variables. Keep the same search philosophy as univariate kriging.
8. **Validate.** Check cross-validation of the primary, cross-variogram reproduction, the secondary's contribution, and the global statistics. Compare full versus collocated cokriging.
9. **Report.** Document the LMC, the PSD checks, the cokriging variant and the validation.

**When to leave this workflow.** The number of direct and cross variograms grows as `K(K+1)/2`. Beyond roughly four to six variables, LMC fitting and cokriging become data-hungry and hard to audit. Move to Workflow C or F.

## Workflow C — Deterministic multivariate (modern decorrelation)

Use when many correlated variables must be estimated or when the LMC is impractical.

1. **Complete stages 1–8**, including imputation if the data are heterotopic.
2. **Transform each variable.** Apply a univariate Gaussian transform, or a ratio/log-ratio transform first if the variables are compositional; see *Compositional Data*.
3. **Decorrelate.** PCA or MAF produces uncorrelated factors. MAF is preferred when spatial autocorrelation matters because it orders factors by spatial continuity, not only by variance.
4. **Model each factor.** Krige the factors independently with their own variograms.
5. **Back-transform.** Invert the decorrelation and the marginal transforms.
6. **Validate.** Check correlation reproduction, the back-transformed histograms, the variogram of the original variables, and the global mean.

**Caution.** Deterministic back-transformation of a decorrelated estimate is not guaranteed to be the conditional expectation in the original space, and the result can be biased for nonlinear transforms. Use this workflow for screening and mapping, not as a substitute for cokriging when unbiasedness matters. PPMT is primarily a simulation transform; do not present PPMT-based estimation as equivalent to cokriging.

## Workflow D — Probabilistic univariate

Use when the decision needs local or global uncertainty: risk, resource classification, drillhole spacing, blending, or recoverable reserves.

1. **Complete stages 1–9** of the common skeleton.
2. **Transform to Gaussian units.** Build a representative declustered distribution and apply quantile-to-quantile normal scores; see *Gaussian Transformation*.
3. **Check the transform.** The normal-score histogram should be approximately standard normal. Ties, detection limits and tails need explicit handling.
4. **Model the variogram in Gaussian space.** Fit nested structures and validate.
5. **Choose the algorithm.** SGS for general conditional work; TBS for large grids; both are described in *Conditional Simulation*.
6. **Set the grid.** Simulate at the data scale, fine enough that an integer number of nodes fills the smallest SMU or block of interest. Do not simulate at the reporting block size.
7. **Set the search and conditioning.** Choose the number of conditioning data, sectors, multiple-grid search, and random path. Check that the variogram is reproduced.
8. **Simulate.** Generate enough realizations (commonly 100) to stabilise the statistics of interest. Use different seeds and paths.
9. **Back-transform.** Apply the inverse transform to each realization, with documented tail treatment.
10. **Upscale.** Average each realization to SMU support in original units, with volume or mass weights.
11. **Validate.** Check histogram and variogram reproduction, data honouring, E-type versus kriging and probability maps at simulation support; then check block histogram, variance reduction, block kriging and grade–tonnage at SMU support; see *Simulation Validation*.
12. **Post-process.** Compute E-type, quantiles, probability above cut-off, grade–tonnage and risk measures at SMU support. Rank realizations if a single model is needed; see *Localization*.

**Optional steps for this workflow.** Detrending is needed only if the mean is non-stationary. Imputation is not needed for a single variable unless secondary data are used. Ratio or log-ratio transforms are needed only if the variable is compositional.

## Workflow E — Probabilistic multivariate (classical LMC)

Use when a few correlated variables must be simulated jointly and the LMC is tractable.

1. **Complete stages 1–9**, including imputation for heterotopic data.
2. **Transform each variable to Gaussian units**, or to log-ratios first if compositional.
3. **Fit the LMC in Gaussian space.** Check positive semi-definiteness of every coefficient matrix.
4. **Choose the cosimulation route.**
   - **Full Gaussian cosimulation:** cokrige all variables at every node and draw from the multivariate conditional Gaussian.
   - **Collocated cosimulation:** use the collocated secondary value with a Markov cross-covariance; cheaper, but ignores nearby secondary data.
   - **Hierarchical simulation:** simulate variables in a geological order, conditioning each on the previous ones.
5. **Simulate.** Use a random path, a documented search and enough realizations.
6. **Back-transform** each variable.
7. **Validate.** Direct and cross variograms, correlation coefficients, histograms, data honouring, and the joint behaviour of the simulated variables.
8. **Post-process** for the decision, averaging realizations to SMU support before applying cut-offs.

## Workflow F — Probabilistic multivariate (modern decorrelation)

Use when there are many variables, nonlinear or complex dependence, or heterotopic sampling. This is the workflow used by Rolo et al. (2026) for a lateritic nickel deposit.

1. **Complete stages 1–9**, including imputation. Most decorrelation transforms require a complete multivariate dataset; impute first.
2. **Decide the transform.**
   - **PCA/MAF:** linear, fast, interpretable, but cannot remove nonlinear dependence. Correlation can be reintroduced when factors are Gaussianised afterwards.
   - **PPMT:** iterative Gaussianisation; removes complex dependence and produces jointly Gaussian, uncorrelated factors. Requires storing every iteration's parameters for the back-transform.
   - **Stepwise conditional transform:** an alternative when variables have a natural order.
3. **Apply the transform per domain.** Do not pool domains with different populations.
4. **Model the variograms.**
   - Model the variograms of the Gaussian-transformed variables rather than the PPMT factors; the nonlinear transforms can degrade spatial continuity.
   - Fit direct variograms for each factor or variable in the principal directions.
5. **Simulate the factors independently** with SGS or TBS. Independence is valid only in the transformed space.
6. **Back-transform** by inverting the steps in reverse order: simulation factors, decorrelation, marginal Gaussian transforms, and any ratio transform.
7. **Upscale.** Average each realization to SMU support in original units, with volume or mass weights.
8. **Validate.** Check:
   - variogram reproduction of the factors against the models;
   - histograms after back-transformation against the declustered data;
   - reproduction of the correlation matrix and scatterplots;
   - data honouring;
   - geological plausibility in sections;
   - block histogram, variance reduction and grade–tonnage at SMU support.
9. **Post-process** for grade–tonnage, classification, risk and planning, applying the cut-off at SMU support.

**Practical note.** PPMT is not a substitute for a valid variogram model. The transform changes the marginal and joint distributions, not the need for spatial continuity. Also, the transform must be inverted with the same parameters used forward; archive them.

## Workflow G — Adding categorical modelling

The categorical variable can play three roles. Choose deliberately.

### G1. Fixed domains

Geology is interpreted once and treated as known. Estimate or simulate grades within each domain.

- Appropriate when contacts are well drilled, logging is consistent and domain uncertainty is small relative to grade uncertainty.
- Risk: deterministic surfaces understate uncertainty and can create artificial grade discontinuities at contacts.
- Use hard domains when contacts are sharp; use soft contacts or a buffer when mineralisation crosses boundaries.

### G2. Estimated categorical model

Produce one categorical model, then treat it as fixed.

- **Indicator kriging** of category indicators, followed by order-relation correction and assignment of the maximum probability.
- **Truncation** of an estimated Gaussian field using thresholds from category proportions.
- **Contact analysis** to decide whether grades are continuous across contacts.
- Appropriate for a single best geological model; it does not represent domain uncertainty.

### G3. Simulated categorical model

Produce many categorical realizations and carry them through to grades.

1. **Code the categories** and check declustered proportions.
2. **Analyse transitions.** Compute downhole and uphole transition probability matrices; the diagonal measures persistence and the off-diagonal entries define the transition rule.
3. **Choose the algorithm.**
   - **SIS** for indicator-based simulation with arbitrary category relationships.
   - **TGS/TPGS** for ordered categories and truncation rules.
   - **MPS** when a training image captures curvilinear or complex geometries.
4. **Build the truncation rule or indicator variograms.** For PGS, infer the underlying Gaussian variogram from indicator variograms, and use transition matrices to define the rule.
5. **Simulate categories.** Condition to drillholes and, where available, geophysics or remote sensing. Validate proportions, transition matrices, sections and contacts.
6. **Propagate to grades.** Two options:
   - **Hierarchical (independent):** use each categorical realization as the domain for a separate grade simulation. Simple, but grades are simulated independently of the categories and cross-boundary correlation is not controlled.
   - **Joint cosimulation:** simulate the categorical and continuous variables jointly (for example PGS cosimulation) so that grades honour soft contacts and the correlation across boundaries.
7. **Validate the combined model.** Check category proportions, grade histograms by category, cross-boundary grade behaviour, and the final grade–tonnage distribution.

**When categorical simulation is optional.** If the decision is insensitive to domain uncertainty, fixed or estimated domains are adequate. If the deposit has sharp, well-drilled contacts, simulation adds little. If contacts are gradual, faulted or poorly drilled, categorical uncertainty can dominate the result and should be simulated.

## Worked example — lateritic nickel (Rolo et al., 2026)

This is a complete modern probabilistic multivariate workflow with categorical simulation. It is a useful template, not a default recipe.

1. **Data.** 337 vertical diamond drillholes, nine geochemical variables, lithology, and ERT geophysics. Domains: limonite (LIM), saprolite (SAP), bedrock (BRK), plus an earthy saprolite (ESAP) defined geochemically.
2. **Grid.** SMU 12.5 × 12.5 × 2 m, refined 5 × 5 × 2 to a 2.5 × 2.5 × 1 m point-support grid, clipped to the deposit polygon and bounded by topography and end-of-hole surfaces.
3. **Variables.** Six of nine variables retained (Ni, Co, Fe, Si, Mg, Al). The subset is **not closed**, so no ratio transform was applied. This is an important judgement: compositional methods apply only when the modelled parts actually form a composition.
4. **Compositing.** 1 m composites per domain.
5. **Declustering.** Cell declustering with a 50 × 50 m window; weights used for variograms and the Gaussian anamorphosis.
6. **Unfolding.** Full 3-D unfolding to the topographic surface using a tetrahedral model, so the weathering profile is approximately horizontal in unfolded coordinates.
7. **Imputation.** Multivariate imputation per domain, using Gaussian-unit direct variograms and six Gaussian components; 100 complete datasets. Samples with all variables missing cannot be imputed.
8. **Transform.** PPMT per domain, with iteration counts of 85, 50 and 70 for LIM, SAP and BRK, chosen from stabilisation of the projection index.
9. **Categorical simulation.** PGS with local category proportions from an SPDE model; transition probability matrices from downhole and uphole data define the truncation rule; the Gaussian variogram is inferred from indicator variograms; 100 realizations. Validation: sections, ERT comparison, and global proportions against declustered data.
10. **Grade simulation.** Variograms of the Gaussian-transformed variables, TBS per PPMT factor, 100 realizations, `75 × 75 × 4 m` search with four sectors and a maximum of 12 samples per sector. Simple kriging conditioning assumes strong stationarity within domains.
11. **Coupling.** Categories and grades were simulated independently; each categorical realization defines the domain for the corresponding grade simulation. Joint PGS cosimulation is the alternative when soft contacts matter.
12. **Validation.** Variograms of the simulated factors before back-transformation; histograms after back-transformation; comparison with ordinary kriging and with kriging using indicator-derived proportions.
13. **Outcome.** An ensemble of grade–tonnage curves and an uncertainty band rather than a single deterministic curve.

The example also illustrates what is optional: no ratio transform because the subset is not closed; imputation because the data are heterotopic; unfolding because the deposit is a weathering profile; categorical simulation because lithology is uncertain between drillholes.

## Optional steps — when to include them

| Step | Include when | Skip when | Consequence of skipping |
| --- | --- | --- | --- |
| **Imputation** | Variables are heterotopic; multivariate transform or cosimulation requires complete data | Data are isotopic, or the method is univariate | Cannot run PPMT/MAF; cokriging loses data |
| **Unfolding** | Tabular, stratiform, folded or weathering-controlled mineralisation | Massive, isotropic or vertically homogeneous deposit | Variograms mix stratigraphic positions; simulations cross stratigraphy |
| **Declustering** | Sampling is preferential (clustered infill, grade control) | Sampling is on a regular grid | Global mean and histogram are biased |
| **Capping** | Outliers dominate the variogram or the estimate | Grades are well behaved, or high grades are real and well sampled | Unstable variogram, overestimation, exaggerated continuity |
| **Detrending** | A large-scale trend is present within a domain | The domain mean is approximately constant | Variogram inflated by trend; kriging drifts |
| **Ratio / log-ratio transform** | Variables are strictly positive and close to a constant sum | The modelled subset does not close, or zeros are structural and untreated | Spurious correlation, closure violations, incoherent subcompositions |
| **Gaussian transform** | Gaussian simulation, MGK, or a Gaussian LMC | Ordinary kriging on well-behaved grades | Gaussian methods unavailable; back-transform complexity avoided |
| **LMC** | Multivariate classical estimation or simulation with a few variables | Many variables, or dependence is nonlinear | Cokriging/cosimulation unavailable |
| **Decorrelation** | Many variables, nonlinear dependence, heterotopic data | Few variables and a tractable LMC | Higher-dimensional modelling becomes impractical |
| **Categorical simulation** | Domain uncertainty affects the decision; contacts are poorly drilled or gradual | Contacts are sharp, well drilled and geology is certain | Uncertainty understated; risk of false precision |

## Deterministic versus probabilistic — what each can and cannot answer

| Question | Deterministic | Probabilistic |
| --- | --- | --- |
| Best estimate of grade at a location | Yes | Yes (E-type) |
| Global tonnage and grade | Yes | Yes |
| Local uncertainty | No | Yes |
| Probability above cut-off | No | Yes |
| Grade–tonnage uncertainty band | No | Yes |
| Joint uncertainty across locations | No | Yes |
| Resource classification by confidence | Limited (kriging variance, distance) | Yes |
| Nonlinear economic optimisation | Biased | Yes |
| Drillhole spacing optimisation | Indirect | Yes |

Deterministic models remain appropriate for public reporting, annual updating and visualisation. Probabilistic models are required when the decision depends on variability or risk, not only on the expected value.

## Life-cycle context

Deutsch (2023) places these workflows in the mine life cycle. The method should match the decision and the risk posture.

| Stage | Typical question | Suitable workflow |
| --- | --- | --- |
| **Prospecting** | Is there a district-scale opportunity? | Simulation with multiple data types; high quantiles; opportunity-seeking |
| **Exploration** | Drill or exit? How much drilling is needed? | Simulation for drillhole spacing and classification; few measured resources |
| **Development** | Confirm selectivity, blending and infrastructure | Refined deterministic model plus simulation for risk and blending |
| **Exploitation** | Update the life-of-mine model; grade control; waste structures | Deterministic LOM model; high-resolution simulation for grade control where value is nonlinear |

Risk posture matters. Prospecting and exploration are opportunity-seeking and focus on high quantiles; short-term planning is approximately risk-neutral; medium- and long-term planning is often risk-averse and focuses on the downside.

## Classical versus modern multivariate

| Criterion | Classical LMC | Modern decorrelation |
| --- | --- | --- |
| Number of variables | Few (about 2–6) | Many |
| Dependence | Linear, second-order | Nonlinear, complex, heteroscedastic |
| Data requirement | Complete or tolerably heterotopic | Usually complete; imputation first |
| Computation | Cokriging at every node is heavy | Independent simulation of factors is lighter |
| Interpretation | Direct: cross-variograms of the original variables | Indirect: factors and transform parameters |
| Validation | Cross-variograms and correlations | Factor variograms, back-transformed histograms and correlations |
| Main risk | Non-positive-definite LMC; over-parameterisation | Transform instability, tail artefacts, back-transform bias |

Neither is universally better. Use the LMC when the variables are few and the dependence is genuinely linear; use decorrelation when dimensionality or nonlinearity makes the LMC unmanageable.

## Validation by workflow

| Workflow | Minimum validation |
| --- | --- |
| A Deterministic univariate | Cross-validation, swath plots, global mean vs declustered, visual sections, alternate model |
| B Deterministic multivariate | Primary cross-validation, cross-variogram reproduction, secondary contribution, global statistics |
| C Deterministic decorrelated | Correlation reproduction, back-transformed histogram and mean, comparison with cokriging on a subset |
| D Probabilistic univariate | Histogram and variogram reproduction, data honouring, E-type vs kriging, grade–tonnage convergence |
| E Probabilistic LMC | Direct and cross variogram reproduction, correlation reproduction, data honouring, PSD of coefficient matrices |
| F Probabilistic decorrelated | Factor variograms, back-transformed histograms, correlation matrix, scatterplots, data honouring |
| G Categorical | Declustered proportions, transition matrices, sections vs geology and geophysics, cross-boundary grade behaviour |

## QC checklist

- [ ] The decision question and required precision are stated before modelling.
- [ ] The workflow is chosen from the decision, not from software availability.
- [ ] The database is validated and the geological model is documented.
- [ ] Domains are justified and supported by contact analysis.
- [ ] Compositing length and support match the mining method and SMU.
- [ ] The support ladder is documented and an integer number of simulation nodes fills the SMU.
- [ ] Declustering is used for every global statistic.
- [ ] Extreme grades are capped or restricted with a documented rule.
- [ ] Missing data are imputed only where the method requires it.
- [ ] Unfolding is used only where the geology justifies it.
- [ ] Trends are modelled or the domain is split.
- [ ] The categorical variable is treated explicitly as fixed, estimated or simulated.
- [ ] The transform is appropriate to the variable type (Gaussian, ratio, log-ratio).
- [ ] Variograms or LMC are fitted in the transformed space.
- [ ] Every LMC coefficient matrix is positive semi-definite.
- [ ] The search neighbourhood is tested, not defaulted.
- [ ] Deterministic models are cross-validated and checked for conditional bias.
- [ ] Probabilistic models reproduce histograms and variograms.
- [ ] Realizations are averaged to the SMU in original units and validated again at block support.
- [ ] Realizations honour the data and the categorical model.
- [ ] Back-transformed results are validated in original units.
- [ ] Cut-offs and grade–tonnage are evaluated at SMU support, not at the reporting block.
- [ ] Resource classification uses a documented, defensible criterion.
- [ ] Results are reconciled with production or an independent model.
- [ ] The audit trail is complete enough for an external reviewer.

## Red flags and stop conditions

Revisit the workflow when:

- the objective is a risk question but the deliverable is a single kriged model;
- a probabilistic study uses one realization for a decision;
- domains are treated as exact when contacts are poorly known;
- the categorical variable is simulated but never validated against proportions or transitions;
- grades are simulated independently of categories when contacts are soft;
- imputation is applied to data that are not heterotopic, or skipped when a multivariate transform requires it;
- unfolding is applied without a geological reason and distorts distances;
- a trend is visible in the variogram map or swath plots but is ignored;
- a compositional dataset is modelled raw, or a non-closed subset is forced through a log-ratio transform;
- the LMC coefficient matrices are not positive semi-definite;
- the decorrelation transform is inverted with different parameters or in the wrong order;
- PPMT factors are variogrammed instead of the Gaussian-transformed variables without justification;
- the search neighbourhood is copied from a previous project;
- deterministic estimates are reported with probabilistic language ("90% confidence");
- simulations are validated only at point support and never at SMU support;
- realizations are averaged in Gaussian or log-ratio units;
- the cut-off is applied at the reporting block rather than the SMU;
- the model is not reconciled or compared with an alternative;
- documentation omits the choices, parameters and validation.

## Reporting and audit trail

Rossi and Deutsch (2014) require documentation at each modular step. Record:

- **Database:** fields, tables, prior audits, loading checks, validation and maintenance procedures.
- **Geology:** interpretation method, sections, wireframes or implicit surfaces, domaining rationale, hard versus soft contacts.
- **Exploratory analysis:** compositing, declustering, capping, contact analysis, trends.
- **Imputation:** variables imputed, method, number of realizations, assumptions, closure handling.
- **Transforms:** Gaussian, ratio or log-ratio; divisor or basis; zero replacement; unfolding; detrending.
- **Categorical model:** categories, proportions, transition matrices, truncation rule or indicator variograms, algorithm, number of realizations.
- **Variography:** experimental variograms, fitted models, anisotropy, LMC and PSD checks, search neighbourhood.
- **Prediction:** kriging or simulation method, parameters, conditioning, number of realizations, seeds.
- **Back-transformation:** method, tails, approximation, parameter archive.
- **Validation:** every check performed, results, and why the model is adequate for its purpose.
- **Classification:** criteria, implementation and checks.
- **Reporting:** tonnages, grades, metal, cut-offs, classes, assumptions, limitations and risk areas.

A useful discipline is a flowchart with inputs, outputs and documentation for each step, plus archived run files and parameters. The standard is not "the software ran"; it is "an independent reviewer can reproduce and defend the result".

## Related skills

The workflow stages map directly to the other skills:

- **Desurveying**, **Compositing** and **Block Model** cover stages 1–3.
- **Stationarity** covers domain definition and the decision of stationarity.
- **Declustering** covers representative distributions.
- **Detrending** covers trend removal.
- **Multivariate Data Imputation** covers missing data.
- **Compositional Data** covers ratio and log-ratio transforms, zeros and cokriging of compositions.
- **Gaussian Transformation** covers normal scores and back-transformation.
- **Variography** covers direct and cross variograms and the LMC.
- **Kriging** covers estimation and search design.
- **Conditional Simulation** covers SGS, TBS and cosimulation.
- **PCA and MAF** and **PPMT** cover modern decorrelation.
- **Truncated Gaussian Simulation** and **Sequential Indicator Simulation** cover categorical simulation.
- **Simulation Validation** covers the checks after simulation.
- **Localization**, **Uniform Conditioning**, **Multigaussian Kriging** and **Multiple Indicator Kriging** cover recoverable reserves and local distributions.

## References

- Rossi, M.E. and Deutsch, C.V. (2014). *Mineral Resource Estimation*. Springer. Chapter 15, Building a Mineral Resource Model; Chapter 11, Resource Model Validations and Reconciliations.
- Deutsch, C.V. (2023). The place of geostatistical simulation through the life cycle of a mineral deposit. *Minerals*, 13(11), 1400.
- Rolo, R., Arief, J. and Yuminti, S. (2026). Probabilistic modeling of lateritic nickel mineral resources. *Minerals*, 16(5), 551.
- Aitchison, J. (1986). *The Statistical Analysis of Compositional Data*. Chapman and Hall.
- Pawlowsky-Glahn, V. and Olea, R.A. (2004). *Geostatistical Analysis of Compositional Data*. Oxford University Press.
- Barnett, R.M., Manchuk, J.G. and Deutsch, C.V. (2016). The projection-pursuit multivariate transform for improved continuous variable modeling. *SPE Journal*, 21(6), 2010–2026.
- Leuangthong, O. and Deutsch, C.V. (2003). Stepwise conditional transformation for simulation of multiple variables. *Mathematical Geology*, 35(2), 155–173.
- Goovaerts, P. (1997). *Geostatistics for Natural Resources Evaluation*. Oxford University Press.
- Deutsch, C.V. and Journel, A.G. (1998). *GSLIB: Geostatistical Software Library and User's Guide*. Oxford University Press.
