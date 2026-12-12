---
name: Locally Varying Anisotropy
description: Model and apply locally varying anisotropy (LVA) in kriging and simulation; build LVA fields from surfaces, axial point data or exhaustive secondary data, choose hard domains, local variogram reorientation or shortest-path distances, and validate non-stationary continuity.
---

# Locally Varying Anisotropy

Standard geostatistics assumes second-order stationarity: one variogram, with one set of anisotropy directions and ranges, applies everywhere in the domain. Many deposits violate this. Folds, faults, porphyry systems, veins and stratigraphic sequences change the direction and magnitude of continuity from place to place.

**Locally varying anisotropy (LVA)** replaces the single variogram with a location-dependent covariance structure — a "trend in the variogram". It is a second-order non-stationarity decision, just as a trend in the mean is a first-order decision.

LVA usually produces more geologically realistic models, but it requires an additional input: the LVA field. Building and validating that field is the hardest part.

## LVA versus dynamic anisotropy

- **Dynamic anisotropy** varies only the *direction* of anisotropy; the magnitude (ranges/ratios) is usually constant.
- **LVA** is the general case: direction and magnitude can both vary. Dynamic anisotropy is a restricted case of LVA, so "LVA" is the preferred term.

## The LVA field

An LVA field assigns anisotropy parameters to every location in the model. The six parameters are:

| Parameter | Meaning |
| --- | --- |
| **Strike (α)** | Angle from geographic north to the strike direction in the horizontal plane |
| **Dip (β)** | Largest acute angle between the horizontal and the bedding/continuity plane |
| **Plunge (θ)** | Angle between the horizontal and the linear structure |
| **Major range** | Range along the direction of maximum continuity |
| **Minor (semi) range** | Range along the minor direction |
| **Vertical range** | Range along the vertical/minor direction |

Two ratios are often used instead of three absolute ranges:

```
r1 = minor range / major range
r2 = vertical range / major range
```

The LVA field may contain more than one variogram structure, with ranges and angles specified for each structure where the software supports it. The field is used to compute the covariance between any two locations, exactly as a stationary variogram is used.

## Three ways to incorporate LVA

The right method depends on how fast anisotropy changes relative to the sample spacing.

| Method | How it works | Use when | Main limitation |
| --- | --- | --- | --- |
| **Hard domain boundaries** | Split the model into domains, each with its own constant variogram | Anisotropy changes abruptly across a mappable boundary; each domain has enough data | Not truly local; needs sufficient sampling per domain |
| **Local reorientation** | Use the covariance at the estimation location and hold it constant within the search neighbourhood | Anisotropy varies smoothly at a scale larger than the sample spacing | Fails when anisotropy changes within the search radius or data are sparse |
| **Shortest path distance (SPD)** | Replace Euclidean distance with a curved distance through the LVA field when computing covariance | Anisotropy varies at or below the sample-spacing scale | Computationally heavier; positive definiteness must be enforced |

### Hard boundaries between domains

When LVA changes abruptly and a hard boundary can be drawn, use multiple estimation domains with a constant variogram in each. This is preferred when the boundary encloses a large volume and every domain has enough samples to infer its histogram, variogram and categories.

Referring to this as "locally varying" is a stretch, but it is the correct first response to abrupt changes. Do not smooth across a hard boundary with a single LVA field.

### Local reorientation of the variogram

At each location being estimated or simulated, take the local anisotropy from the LVA field and use it to compute covariances within the search neighbourhood. The anisotropy is assumed constant inside that neighbourhood.

- Appropriate when continuity varies smoothly and at a scale larger than the data spacing.
- Requires sufficient sampling in all parts of the domain.
- If samples are widely spaced relative to the scale of anisotropy change, the constant-within-neighbourhood assumption breaks down and estimates can be inaccurate.
- Implementation is relatively simple: the kriging equations are unchanged; only the covariance/anisotropic distance changes.

### Shortest-path distance (SPD)

When anisotropy varies within the search neighbourhood, no single local reorientation is adequate. SPD methods compute a curved path between locations that follows the LVA field, and use that path length in the covariance.

- The curved path can be **shorter** than the straight line because distance is discounted when travelling along the direction of continuity. In the lesson's example, the curved SPD is 27% shorter than the Euclidean path, so a straight-line distance underestimates how correlated the two locations are.
- A common implementation builds a graph of piecewise-linear segments and applies Dijkstra's algorithm, computing each segment length with the local anisotropy. Any shortest-path algorithm can be used.
- The result is a non-Euclidean distance matrix between data and estimation locations.

**Positive-definiteness warning.** Substituting non-Euclidean distances directly into a variogram does not guarantee a positive-definite covariance matrix. Two fixes:

1. **Adjust the covariance matrix** until it is positive definite. This requires many SPD calculations and is practical only for small 2-D problems.
2. **Multidimensional scaling (MDS)** embeds the samples in a higher-dimensional Euclidean space where Euclidean distances are appropriate, then model an omnidirectional variogram in that embedding. Landmark MDS is efficient for large 3-D grids, but introduces some bias, especially at short distances.

Always confirm how the software handles positive definiteness; do not assume that an SPD distance is a valid variogram distance.

## Building the LVA field

The LVA field is the critical input and the main source of uncertainty. Three data sources are common.

### Structural surfaces

When continuity follows a known surface, the surface tangent gives the local orientation. Software can usually compute the surface dip and derive the angles.

- This gives direction, not magnitude; magnitude is often kept constant within a domain. That is the "dynamic anisotropy" case.
- If the controlling geometry can be modelled by a coordinate transformation — stratigraphic flattening, vein straightening, cylindrical/spherical unfolding — **prefer the transformation**. It directly models the feature that controls continuity and generally outperforms LVA built from the same surfaces.

### Point orientation data

Orientation measurements (dipmeter, hand-placed angles, structural readings) are **axial**: a direction of 45° is equivalent to 45° + 180°. Naive averaging of angles is wrong.

- **2-D axial data:** double the angles, estimate the sine and cosine fields, reconstruct the angles, then divide by 2. Doubling maps 0° and 180° to the same sine/cosine values and handles the wrap at 180°/0°.
- **3-D axial data:** convert strike/dip/plunge (or roll/pitch/yaw) to quaternions, align them to a common reference frame, form a weighted average quaternion, normalise it, and convert back to Euler angles. Quaternion components can be estimated exhaustively like sine/cosine in 2-D.
- The resulting angle field is usually noisy and must be smoothed.

### Exhaustive secondary data

When a dense secondary variable shares the local anisotropy of the primary variable (seismic, geophysics, a dense kriged map), extract the LVA field from it using a moving window:

- compute the local gradient field;
- compute the moment of inertia or covariance map of the window;
- infer the local orientation from the dominant direction.

Different window methods perform differently; there is no universal best. The angles are often noisy, so smooth the LVA field afterwards. Try several extraction methods and choose the one that is most geologically defensible.

### The field must be smooth

An LVA field is a trend in anisotropy, so it should vary smoothly in space, like a trend in the mean. Noisy, cell-by-cell angles produce unstable covariances and artefacts. Smooth the field, but do not smooth across hard geological boundaries.

## Workflow

1. **Decide whether LVA is needed.** Compare the stationary variogram with geological evidence. If continuity orientation or ranges clearly change within the domain, LVA is justified.
2. **Check for abrupt boundaries.** If anisotropy changes abruptly across a mappable contact, use separate domains first. Do not force a continuous LVA field across a hard boundary.
3. **Check whether a coordinate transformation is better.** Stratigraphic flattening, unfolding or vein straightening may solve the problem more directly than LVA.
4. **Choose the method by scale.**
   - variation much larger than data spacing → local reorientation;
   - variation at or below data spacing → SPD;
   - abrupt + mappable → hard domains.
5. **Build the LVA field** from surfaces, axial point data or exhaustive secondary data. Handle axial data correctly and smooth the result.
6. **Validate the field.** Check it against geology; look for implausible rotations, noise, and discontinuities. Compare it with the structural model.
7. **Run kriging or simulation** with the LVA-aware covariance. For SPD, confirm the positive-definiteness treatment.
8. **Compare with a stationary model.** LVA should improve geological realism and estimation where continuity truly varies; if it does not, the field or method is suspect.
9. **Cross-validate and inspect residuals.** Check for artefacts near the LVA field's transitions and in sparsely sampled areas.
10. **Document** the field source, smoothing, method, parameters and validation.

## QC checklist

- [ ] LVA is justified by geology, not applied by default.
- [ ] Abrupt changes are handled by hard domains, not by a smeared LVA field.
- [ ] Coordinate transformations were considered before LVA.
- [ ] The method matches the scale of anisotropy change relative to sample spacing.
- [ ] The LVA field is smooth, geologically plausible and free of cell-by-cell noise.
- [ ] 2-D axial data use the angle-doubling approach; 3-D axial data use quaternions.
- [ ] The field is not extrapolated far beyond the data or secondary coverage.
- [ ] The LVA field covers every location used in estimation/simulation.
- [ ] Local reorientation is not used where anisotropy changes within the search radius.
- [ ] SPD positive definiteness is enforced (matrix adjustment or MDS).
- [ ] MDS embedding bias at short distances is understood.
- [ ] Sufficient samples exist to infer the variogram and histogram.
- [ ] The LVA model is compared with a stationary model.
- [ ] Cross-validation and residual maps show no new artefacts.
- [ ] The field and all parameters are documented.

## Red flags and stop conditions

Revisit the approach when:

- the LVA field is noisy, discontinuous, or rotates implausibly between adjacent cells;
- a hard geological boundary is crossed by a single LVA field;
- local reorientation is used while the field changes materially inside the search neighbourhood;
- SPD distances are inserted into kriging with no positive-definiteness check;
- MDS is used without checking short-distance distortion;
- axial orientation data were averaged as ordinary angles;
- the field is built from sparse or remote secondary data and extrapolated with confidence;
- there are too few samples to infer a variogram, yet LVA adds many more parameters;
- LVA is used where stratigraphic or vein coordinates would be simpler and better;
- the LVA model has not been compared with a stationary model;
- the LVA field's uncertainty is ignored.

## Reporting

Record:

- why LVA was needed, with geological evidence;
- method chosen: hard domains, local reorientation or SPD;
- LVA field source (surfaces, point data, exhaustive data) and processing;
- angle conventions and axial-data handling;
- smoothing applied to the field;
- number of structures and ranges/ratios per structure;
- positive-definiteness treatment for SPD;
- software and implementation details;
- validation against a stationary model and cross-validation results;
- sensitivity to the LVA field and its uncertainty.

## Related skills

LVA is a second-order non-stationarity decision; see **Stationarity** for the domain framework. The underlying variogram and anisotropy definitions are in **Variography**, and the estimation workflow is in **Kriging**.

## Reference

Ghosh, D., Zhang, B. and Boisvert, J. (2024). Locally Varying Anisotropy. In J.L. Deutsch (Ed.), *Geostatistics Lessons*. https://geostatisticslessons.com/lessons/lva

Key sources cited in the lesson: Boisvert and Deutsch (2011) for kriging and SGS with LVA using non-Euclidean distances; Boisvert, Manchuk and Deutsch (2009) for kriging with LVA; Lillah and Boisvert (2015) for LVA field inference; Machuca-Mory and Deutsch (2007) for local variogram reorientation; Davis and Curriero (2019) for non-Euclidean covariance matrices.
