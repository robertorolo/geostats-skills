---
name: Desurveying
description: Desurvey drillholes from collar and downhole survey data (tangential, balanced tangential, minimum curvature/spherical arcs); choose and document a method, compute 3D traces, validate trajectories, and prevent mismatches between geological modelling and resource estimation.
---

# Desurveying Drillholes

Desurveying converts measured depth plus downhole orientation (inclination/plunge and azimuth/dip direction) into 3D coordinates along a drillhole. The true path between survey stations is unknown, so every method is an assumption. The assumption you choose changes where samples, contacts and domain boundaries sit, and therefore changes the estimate.

Use this skill whenever you:

- build or audit a drillhole trace, collar/survey/assay tables;
- snap geological contacts or domains to drillhole intercepts;
- composite assays to domain boundaries;
- compare data between software packages, or between the geologist's model and the resource geologist's estimate;
- see "why don't the drillholes line up with the solids?".

## Core conventions

Agree and record these before computing anything:

| Quantity | Convention used here | Notes |
| --- | --- | --- |
| `md` | Measured depth along hole | Monotonic increasing, metres |
| `inc` | Inclination from vertical (0° = straight down, 90° = horizontal) | Some tools call it dip/plunge; a downward dip of −60° means `inc = 60` only if the sign convention is agreed |
| `azi` | Azimuth clockwise from north | 0–360; dip direction for the hole |
| `x` | Easting | — |
| `y` | Northing | — |
| `z` | True vertical depth (TVD), positive **down** | Add collar elevation to get elevation |

Do not mix conventions between datasets or software. A sign flip on inclination or a 90° azimuth rotation silently corrupts the whole trace.

## Methods

All three methods below integrate interval by interval from the collar. For interval `i` with length `Δ = md[i+1] − md[i]`, start angles `(inc1, azi1)` and end angles `(inc2, azi2)`:

**Tangential** — uses the orientation at the *start* of the interval; the path is a straight line, orientation changes abruptly at each station.

```
Δx = Δ · sin(inc1) · sin(azi1)
Δy = Δ · sin(inc1) · cos(azi1)
Δz = Δ · cos(inc1)
```

**Balanced tangential** — assumes orientation changes gradually; averages the two station directions and treats the interval as a straight line.

```
Δx = Δ/2 · [sin(inc1)·sin(azi1) + sin(inc2)·sin(azi2)]
Δy = Δ/2 · [sin(inc1)·cos(azi1) + sin(inc2)·cos(azi2)]
Δz = Δ/2 · [cos(inc1) + cos(inc2)]
```

**Minimum curvature (spherical arcs)** — treats the interval as an arc of a great circle; the most realistic of the three. Compute the dogleg angle `β` and ratio factor `RF`:

```
β  = acos( cos(inc1)·cos(inc2) + sin(inc1)·sin(inc2)·cos(azi2 − azi1) )
RF = 1                      if β is ~0
RF = 2/β · tan(β/2)         otherwise          (β in radians)

Δx = Δ/2 · [sin(inc1)·sin(azi1) + sin(inc2)·sin(azi2)] · RF
Δy = Δ/2 · [sin(inc1)·cos(azi1) + sin(inc2)·cos(azi2)] · RF
Δz = Δ/2 · [cos(inc1) + cos(inc2)] · RF
```

Guard the `β ≈ 0` case: `2/β·tan(β/2) → 1`, but evaluating it directly gives `0/0`. Use a small-angle threshold (e.g. `β < 1e-8` rad) and clamp `RF` to a sane maximum (e.g. 10) so near-180° doglegs cannot explode the coordinates.

## Choosing a method

| Situation | Reasonable choice |
| --- | --- |
| Default for resource estimation and any curved hole | **Minimum curvature** |
| Short holes, frequent surveys, near-vertical holes | Tangential is acceptable |
| Legacy data where the historical method is known and documented | Keep it, but record it and check the impact |
| Method not stated in source data or software metadata | Treat as unknown; test sensitivity before adopting |

Rules that matter more than the choice itself:

1. **Use one method across the whole workflow.** The geologist's modelling software and the resource geologist's estimation software must desurvey identically. A silent difference in default method shifts domains relative to the holes.
2. **Document the method** in the project/QA metadata and in the resource report. "Software default" is not documentation.
3. **Test sensitivity** when the hole is deep, strongly curved, or sparsely surveyed. Desurvey with at least two methods and report the maximum coordinate difference at end of hole and at mineralised intervals.

## Workflow

1. **Validate inputs before desurveying.**
   - Collar has valid `x`, `y`, `z`, and a unique hole ID.
   - Survey `md` is strictly increasing; first station is at or near the collar; last station reaches or exceeds the hole's final depth.
   - Inclination in `[0, 180]` (or `[−90, 90]` per convention) and azimuth in `[0, 360]`; flag nulls and duplicated depths.
   - Assay intervals lie inside the surveyed depth range; flag overlaps and gaps.
2. **Check the collar/first-station relationship.** A first survey at depth 0 with nonzero inclination means the hole left the collar at an angle — do not force a vertical segment unless the source says so.
3. **Desurvey** with the agreed method to a fine, regular output step (commonly 0.5–1 m, or at least every survey interval and domain/sample boundary).
4. **Validate the trace.**
   - `TVD ≤ MD` everywhere.
   - Trace is continuous; no jumps between consecutive intervals.
   - End-of-hole coordinate is consistent with the known final depth and the overall hole direction; compare against any surveyed or surveyed-and-corrected reference.
   - Dogleg severity per interval is plausible; flag extreme values (often > 3–5°/30 m, project-dependent) for review.
5. **Lock the trace** and use the same trace for contacts, domaining, compositing and estimation. Do not let different packages re-desurvey the same hole with different defaults.
6. **Composite after desurveying**, honouring domain boundaries in the desurveyed (3D) space, not in measured-depth space.

## Common failure modes

- **Different software defaults.** Geological modelling in one package and estimation in another can put domain boundaries and samples in different places. The mismatch is then amplified by compositing to boundaries: high-grade samples can be excluded and waste included, which can undermine a marginal project.
- **Long survey intervals / high curvature.** Straight-line methods diverge most here; prefer minimum curvature and consider inserting synthetic stations only with a documented basis.
- **Abrupt-orientation assumption.** Tangential's instantaneous direction change is physically unrealistic; its error grows with interval length.
- **Silent sign/convention errors.** Inclination measured up instead of down, or azimuth from a non-north reference, produces a mirrored or rotated trace that still looks plausible.
- **Desurveying only the assays.** Contacts and domain wireframes must be built on the same trace; mixing traces reintroduces the mismatch.
- **Forcing the first interval vertical.** This injects a fake segment and offsets everything below it.
- **No record of method changes.** If the method changes mid-project, old and new holes are not comparable; record the change and its date and re-desurvey consistently.

## QA checklist

- [ ] Method chosen and written into project metadata and reporting.
- [ ] Same method used by every package and every worker on the project.
- [ ] Collar, survey and assay tables pass the validation above.
- [ ] First-station behaviour is intentional and documented.
- [ ] Trace validated: monotonic MD, `TVD ≤ MD`, no discontinuities, plausible doglegs.
- [ ] End-of-hole coordinate checked against a reference.
- [ ] Sensitivity run on at least one deep/curved hole; difference quantified.
- [ ] Domains, contacts and composites all reference the same trace.

## Reporting

When you report a desurveying result, state: method, angle conventions, survey interval range, output step, validation performed, and (if relevant) the maximum difference versus an alternative method. This lets a reviewer reproduce the trace and judge whether the method is fit for the estimate.

## Related skills

The desurveyed trace is the geometry used by **Compositing**, **Block Model** and **Kriging**.

## Reference

Cunningham, M. (2025). *Why does the desurveying method for drillholes matter?* AusIMM Bulletin. https://www.ausimm.com/bulletin/bulletin-articles/why-does-the-desurveying-method-for-drillholes-matter/
