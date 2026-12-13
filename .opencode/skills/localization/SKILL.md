---
name: Localization
description: Convert probabilistic resource models (simulation, uniform conditioning, MIK, multi-Gaussian kriging) into a single deterministic SMU model; define panels, build the localizing variable, discretize panel distributions and assign grades by rank.
---

# Localization of Probabilistic Resource Models

Simulation, uniform conditioning (UC) and multiple indicator kriging (MIK) produce distributions of possible grades at unsampled locations. Many mine planning packages accept only one deterministic model. Localization reduces a probabilistic model to a single SMU model that reproduces the panel-scale distribution of the source model.

Localization was introduced as an extension of UC (Abzalov, 2006) and generalizes to MIK, multi-Gaussian kriging (MGK) and simulation (Boisvert and Deutsch, 2012; Hardtke et al., 2011; Daniels and Deutsch, 2014).

## What localization is — and is not

- **It is** a way to place the grades from a probabilistic model into SMU locations while preserving the distribution within each panel.
- **It is not** a new estimator. It does not create information about where the ore is; it uses a ranking variable to arrange the grades that the source model already predicted.
- **It is not** a substitute for the probabilistic model. The localized model is one plausible arrangement; uncertainty remains in the source model.

An alternative is ordinary kriging or inverse distance with a search calibrated to a change-of-support model. That produces a smooth single model, but it does not reproduce the SMU histogram. Localization is preferred when histogram and grade–tonnage reproduction matter more than local smoothness.

## Scales of relevance

| Scale | Role |
| --- | --- |
| **Domain (A)** | Stationary geological volume; localization proceeds within it |
| **Data** | Drillhole composites at sample support |
| **SMU** | Smallest volume mined separately; typically bench height × 1–3× grade-control spacing |
| **Panel** | Group of SMUs whose distribution is considered well informed |

Guidance:

- Domains should be geologically homogeneous and contain tens to hundreds of panels.
- Panels should contain roughly **50–100 SMUs** and be about one to two times the bench height, with a geometry close to a volume that could actually be mined.
- Panels should be as homogeneous as possible; if mineralisation has strong vertical continuity, give the panel a significant vertical extent.
- SMUs should nest neatly in the panel grid.

## Inputs required

Localization needs three things:

1. **A localizing variable** at the SMU scale — a smooth ranking variable, commonly ordinary kriging at the SMU block size, or the E-type model from simulation.
2. **A full distribution of uncertainty for each SMU** — from simulation, UC/LUC, MIK or MGK.
3. **A panel definition** assigning every SMU to a panel.

The localizing variable is used only for ranking. Its kriged values are not written into the final model, so it does not smooth the grade histogram.

## The algorithm

Process one panel at a time.

### 1. Combine the SMU distributions into a panel distribution

Each SMU in the panel has a local distribution. Combine them into a single CDF of SMU grades for the panel.

### 2. Discretize the panel distribution

Divide the panel CDF into exactly as many equal-probability classes as there are SMUs in that panel. The number of SMUs can vary where geological boundaries cut the panel.

Take a representative value from each class:

- the **mean** of the class is simple and unbiased;
- the **median** is also used;
- a **random draw** within the class can better capture the tails of the distribution.

### 3. Rank the SMUs and assign grades

Rank the SMUs in the panel by the localizing variable, from lowest to highest. Assign the lowest grade class to the lowest-ranked SMU, the second class to the second, and so on until every SMU has a grade.

The result is one localized SMU model per panel, and a complete model over the domain.

## What not to do

- **Do not assign grades randomly** within the panel. The result is very noisy.
- **Do not assign grades in a regular order** (for example from the bottom-left corner). The result shows artificial stripes.
- **Do not use a noisy ranking variable.** The localizing variable should be smooth; otherwise the arrangement is unstable.
- **Do not localize across hard domain boundaries** unless the boundary handling explicitly allows it.

The central idea is simple: put low values in the low-grade parts of the panel and high values in the high-grade parts, as indicated by the ranking variable.

## Source models

| Source | SMU distribution comes from | Localization notes |
| --- | --- | --- |
| **Simulation (SGS, turning bands, etc.)** | Realisations block-averaged to SMU size | Often the most flexible; E-type is a natural ranking variable |
| **Uniform conditioning (UC)** | UC SMU distribution per panel; localization gives **LUC** | See **Uniform Conditioning** for the UC theory and change of support |
| **Multiple indicator kriging (MIK)** | Indicator-derived conditional distributions, post-processed to SMU support | Localized indicator kriging (LIK); watch order relations and the change of support |
| **Multi-Gaussian kriging (MGK)** | Local Gaussian conditional distributions | Requires Gaussian transform and change of support |

For simulation, localisation preserves the joint uncertainty of the realisations only through the set of realisations; a single localized model is still one arrangement.

## Panel design and artefacts

Localization is valid at the **panel scale**, not at the individual-SMU scale. Panel boundaries can create visible artefacts: a high value at the edge of one panel next to a low value in the neighbouring panel. These artefacts are a reminder of the method's resolution, not geology.

Ways to reduce artefacts:

- make panels follow homogeneous volumes rather than an arbitrary regular grid;
- randomly assign SMUs to panels so there are no distinct panel edges;
- add randomness to the grade chosen within each class;
- use a smooth localizing variable and a sensible panel size.

If conventional mine planning uses the localized model, restrict it to the panel scale where possible. Long-range planning is the natural use; short-term grade control is not.

## Workflow

1. **Choose the source model** (simulation, UC, MIK, MGK) and confirm its SMU distributions are available.
2. **Define domains, SMU size and panels.** Panels should contain tens of SMUs and reflect likely mining volumes.
3. **Build the localizing variable** at the SMU scale. Use OK at the SMU block size or the E-type model; check that it is smooth and correlated with grade.
4. **Combine SMU distributions** within each panel into a panel CDF.
5. **Discretize** into one equal-probability class per SMU.
6. **Rank and assign** grades by the localizing variable.
7. **Assemble the localized model** and inspect it in section and plan.
8. **Validate** the localized histogram and grade–tonnage curve against the source model.
9. **Inspect panel boundaries** for artefacts and decide whether panel assignment or class sampling should change.
10. **Document** the source model, panels, SMU size, ranking variable and discretization.
11. **Retain the probabilistic model** for uncertainty, risk and reconciliation.

## QC checklist

- [ ] Domains, SMU size and panel size are defined and justified.
- [ ] Panels contain a reasonable number of SMUs (roughly 50–100).
- [ ] The localizing variable is smooth and correlated with the grade being localized.
- [ ] The localizing variable is at the SMU scale and is not itself written into the final model.
- [ ] The number of grade classes equals the number of SMUs in each panel.
- [ ] Class representatives are mean, median or random draws, not arbitrary values.
- [ ] Grades are assigned by rank, not randomly or in a regular pattern.
- [ ] The localized histogram and grade–tonnage curve match the source model at panel scale.
- [ ] Panel-edge artefacts have been inspected and mitigated where practical.
- [ ] The model is not used below the panel scale without acknowledging the loss of resolution.
- [ ] The underlying probabilistic model is retained.
- [ ] Everything is documented and reproducible.

## Red flags and stop conditions

Revisit the approach when:

- the localizing variable is noisy or poorly correlated with grade;
- grades are assigned randomly or in a regular spatial order;
- panels contain too few SMUs for a stable distribution;
- the localized histogram or grade–tonnage curve does not match the source;
- panel-edge artefacts dominate the visual appearance;
- the model is used for short-term grade control or SMU-scale decisions;
- the source model is not actually probabilistic at the SMU scale;
- the localized model is presented as the only possible grade arrangement;
- the probabilistic model has been discarded.

## Reporting

Record:

- source model (simulation, UC/LUC, MIK, MGK) and its parameters;
- domains, SMU size and panel definition;
- localizing variable and how it was built;
- number of SMUs and grade classes per panel;
- class representative method (mean, median, random);
- panel assignment method (regular or random);
- validation against the source histogram and grade–tonnage curve;
- artefact assessment;
- limitations on use (panel scale, long-range planning, not grade control).

## Related skills

The probabilistic source may be **Uniform Conditioning** (LUC), and the workflow depends on **Kriging** for the localizing variable, **Gaussian Transformation** for Gaussian-based sources, **Variography** for the underlying continuity, and **Stationarity** for domains. **Conditional Simulation** supplies realizations; when those realizations are averaged directly to SMU support, that is the direct route and does not require a localizing variable.

## References

- Amihere, N. and Deutsch, C.V. (2022). Localization of Probabilistic Resource Models. In J.L. Deutsch (Ed.), *Geostatistics Lessons*. https://geostatisticslessons.com/lessons/localization
- Abzalov, M. (2006). Localised uniform conditioning (LUC): a new approach for direct modelling of small blocks. *Mathematical Geology*, 38(4), 393–411.
- Boisvert, J.B. and Deutsch, C.V. (2012). A short note on a general framework and software for localization of mining reserves. CCG Annual Report 14, Paper 313.
- Hardtke, W., Allen, L. and Douglas, I. (2011). Localised indicator kriging. *35th APCOM Symposium*, 141–147.
- Daniels, B. and Deutsch, C.V. (2014). Case study on localization. CCG Annual Report 16, Paper 303.
