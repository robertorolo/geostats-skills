---
name: Compositional Data
description: Analyse and model compositional geochemical, mineralogical and facies data; work in the simplex with closure, log-ratio transforms (ALR, CLR, MLR, ILR), zero replacement, compositional covariances, cokriging and simulation, and valid back-transformation.
---

# Compositional Data

Compositional data are multivariate data whose components represent parts of a whole. They are measured on the same scale (fractions, percent, ppm) and are constrained to a constant sum:

```
x = (x_1, …, x_D),   x_i ≥ 0,   Σ_i x_i = c
```

where `c` is 1 for fractions, 100 for percent, or `10^6` for ppm. A constant-sum data set is a **closed array**. Examples in earth science include:

- geochemical oxides and elements;
- mineral proportions;
- fluid saturations (oil, water, gas);
- facies or lithology proportions;
- porosity components.

The constant-sum constraint has consequences that make ordinary statistics and ordinary geostatistics invalid or misleading.

## Why raw compositional statistics fail

The components are not free to vary independently. Consequences:

- **Negative bias in covariance.** Because the components sum to a constant, every row of the covariance matrix satisfies  
  `Cov(x_1,x_2) + Cov(x_1,x_3) + … + Cov(x_1,x_D) = −Var(x_1)`,  
  so at least one covariance in each row must be negative.
- **Spurious correlation.** Correlations are not free to range over `[−1, 1]`; they can be forced negative or positive by the closure.
- **Subcompositional incoherence.** Covariances and correlations from a subcomposition are not related to those of the full composition in a simple way.
- **Null correlation.** Two components can show nonzero correlation even when they are uncorrelated in the underlying basis that generated the composition.

Raw covariances and correlations therefore cannot be interpreted as ordinary multivariate statistics. The same problems carry into raw spatial covariances and variograms.

## The simplex

A `D`-part composition lies on a `(D−1)`-dimensional simplex embedded in `R^D`; one component is determined by the others. The vertices represent 100% of one component; the opposite sides represent zero of it.

Two operations are fundamental:

- **Closure** — rescale a non-negative vector to the required sum:

```
ζ(w)_i = w_i / Σ_j w_j
```

- **Subcomposition** — take a subset of components and close it.
- **Amalgamation** — combine mutually exclusive groups of components into new components.
- **Inclusive amalgamation** — allow components to contribute to more than one group (for example element-to-mineral stoichiometry); define a `B × D` allocation matrix whose columns sum to the total.

Compositions can be **multi-way** (classified by two or more groupings) or **multi-stage** (formed through a sequence of processes). Both affect how subcompositions and amalgamations should be interpreted.

## Log-ratio transforms

The standard solution is to work with log-ratios, which are scale-invariant and avoid the closure-induced artefacts. The main transforms:

| Transform | Definition | Properties | Cautions |
| --- | --- | --- | --- |
| **ALR** (additive) | `y_i = log(x_i / x_D)`, `i = 1…D−1` | Maps the simplex to `R^{D−1}`; simple; one-to-one | Requires a fixed divisor; axes are not orthogonal (60°); not isometric |
| **CLR** (centered) | `y_i = log(x_i / g(x))`, `g(x)` geometric mean | Orthogonal axes; maps to a plane in `R^D` | `Σ y_i = 0`; covariance matrix is singular; not suitable for standard LMC/cokriging |
| **MLR** (multiplicative) | Log-ratio using a filler/remainder rather than one component | Useful for relationships between groups of components | Divisor is the filler required for closure; interpret carefully |
| **ILR** (isometric) | Inner products of `clr(x)` with an orthonormal basis | Orthonormal, isometric; full-rank coordinates; standard multivariate methods apply | Requires choosing a basis; interpretation is less direct |

### ALR

```
y_i = log(x_i / x_D),        i = 1…D−1
x_i = exp(y_i) / (Σ_j exp(y_j) + 1)
x_D = 1 / (Σ_j exp(y_j) + 1)
```

Scale to the constant sum `c` if needed. The divisor `x_D` must be consistent across the data set.

### CLR

```
y_i = log(x_i / g(x)),       g(x) = (Π_j x_j)^{1/D}
x_i = exp(y_i) / Σ_j exp(y_j)
```

The transformed vector sums to zero, so its covariance matrix is singular. Do not fit a conventional LMC to a CLR covariance matrix and expect a valid cokriging model.

### ILR

```
y_i = <x, e_i>_a
```

where `e_i` are orthonormal basis vectors in the Aitchison geometry and the Aitchison inner product is the Euclidean inner product of CLR-transformed vectors. ILR produces full-rank, orthonormal coordinates; the price is choosing and interpreting the basis.

### Which transform?

- **ALR** is the simplest for cokriging and for a single divisor; it is the most common in compositional geostatistics.
- **CLR** is useful for exploratory analysis and for methods that can handle singular covariance, but not for standard LMC/cokriging.
- **ILR** is preferred when standard multivariate methods require full-rank orthonormal coordinates.
- **MLR** is useful for specific group-ratio questions.

Always state the transform, the divisor or basis, and the constant sum. Do not mix transforms across stages without documenting it.

## Zeros

Log-ratios require positive components. Zeros are a central practical problem.

### Essential (structural) zeros

An essential zero means the component is exactly absent — for example, a mineral not present in a rock, or oil saturation below the water table.

Guidance:

- do **not** replace essential zeros with an arbitrary small value;
- split the data into populations where the zero is structural (for example rock types);
- amalgamate components if the zero pattern makes a component redundant;
- if neither works, a two-stage binary/continuous model may be needed; this remains an open research area.

### Rounded zeros

A rounded zero is below the measurement precision or detection limit; the true value is positive but unknown. Treat it as a missing/censored value.

For a small proportion of zeros (roughly less than 10%), non-parametric replacement is common:

- **Additive replacement** — add a small `δ` to zeros and subtract a compensating amount from non-zeros; simple but not subcompositionally coherent.
- **Simple replacement** — replace zeros with small values and reclose; common but changes all components.
- **Multiplicative replacement** — replace zeros with `δ_j` and rescale non-zeros by `(1 − Σδ_k/c)`; preserves ratios and the covariance of the non-zero parts, and is generally preferred over additive replacement.

For many zeros, parametric replacement is recommended: EM, multiple imputation, or a modified EM designed for compositional data. The missing-data mechanism matters: rounded zeros in geology are often **NMAR** because the value is below detection.

Multiplicative replacement:

```
r_j = δ_j                              if x_j = 0
r_j = (1 − Σ_{k: x_k=0} δ_k / c) · x_j  if x_j > 0
```

Then reclose to `c`.

### Zeros that are really essential

A rounded zero may actually be an essential zero. If the element is genuinely absent, replacing it with a positive value is wrong. Decide from geology and the analytical method; a two-stage treatment may be required.

## Covariance and variogram structure

Do not compute raw covariances or variograms of the closed components and use them for cokriging.

### ALR covariance

For a fixed divisor `x_D`:

```
C_ij^alr(h) = Cov{ log(x_i(u)/x_D(u)), log(x_j(u+h)/x_D(u+h)) }
```

ALR covariances and variograms avoid negative bias and null correlation and are subcompositionally coherent. The ALR semivariogram matrix satisfies:

```
Γ(0) = 0
Γ(h) = Γᵀ(h) = Γ(−h)
|γ_ij(h)| ≤ sqrt(γ_ii(h) · γ_jj(h))
```

so the matrix is positive semi-definite. This is the natural basis for an LMC and cokriging.

### CLR covariance

CLR covariances are singular because the transformed components sum to zero:

```
C(h)·1 = 0 for all h
```

The singularity is not handled by standard LMC fitting or cokriging software. Do not use CLR and then fit a conventional LMC.

### ILR covariance

ILR coordinates are full-rank and orthonormal; standard multivariate covariance and LMC methods can be applied. The interpretation of the coordinates depends on the chosen basis.

## Cokriging compositions

Cokriging is the natural linear estimator for a multivariate composition. The general estimator uses a matrix of weights `Φ_k`:

```
x*(u_0) = (I − Σ_k Φ_k)·μ + Σ_k Φ_k·x(u_k)
```

Variants include simple, ordinary, universal, normal and lognormal cokriging. For compositions:

### ALR cokriging

Transform to ALR, cokrige the `D−1` coordinates, then apply the inverse ALR:

```
x*(u_0) = alr⁻¹( c + Σ_k Φ_k · alr[x(u_k)] )
```

Properties:

- exact interpolation of the data;
- smoothing, as with ordinary kriging;
- if the composition follows an additive logistic normal distribution, the ALR coordinates are multivariate normal and the cokriging estimate is best and unbiased **in ALR space**;
- there is **no analytical back-transformation** for the expected value and variance of the composition. Approximations such as multivariate Gauss–Hermite quadrature exist, but optimality and unbiasedness in the simplex are not guaranteed.

Consequences:

- use ALR cokriging for interpolation and mapping where exactness and smoothing are the goal;
- do not interpret the back-transformed mean and variance as if they were ordinary kriging moments;
- report the transform and the approximation used.

### Direct compositional cokriging

An alternative formulates cokriging directly in the simplex as a constrained optimisation:

- components nonnegative: `x*(u_0) ≥ 0`;
- constant sum: `1ᵀx*(u_0) = c`;
- ordinary cokriging weights: `Σ_k Φ_k = I`.

This can handle zeros and respects the constraints, but its optimality properties are less established than ALR cokriging.

### CLR cokriging

Avoid it with standard LMC software because of the singular covariance. Use ALR or ILR, or a method designed for singular systems.

## Simulation

Simulation of compositions is less developed than cokriging.

### ALR cokriging simulation

If the composition is additive logistic normal, the ALR coordinates are multivariate normal. At each node:

- cokriging gives the conditional mean vector and covariance matrix in ALR space;
- draw a vector from the multivariate normal conditional distribution;
- apply the inverse ALR to obtain a simulated composition;
- add the simulated composition to the conditioning data and continue.

The resulting compositions are nonnegative and sum to the constant. However:

- the covariance between known and simulated compositions is not necessarily correct;
- the covariance between simulated compositions is not necessarily correct;
- reproduction of global variograms, means and variances in the simplex is not guaranteed;
- the method is an active research area, not a settled workflow.

### Compositional kriging simulation

Simulation directly with compositional kriging is even less established: the simplex lacks a conventional covariance/cross-covariance definition, and the multivariate conditional distribution is not defined by the compositional kriging system alone. Do not present it as a mature uncertainty method without strong caveats.

## Workflow

1. **Confirm the data are compositional.** Check the constant sum and the measurement scale.
2. **Inspect zeros.** Classify essential vs rounded; decide the population split or replacement strategy.
3. **Choose a transform.** ALR for cokriging; ILR for orthonormal multivariate work; CLR only for exploratory analysis or methods that handle singularity.
4. **Apply the transform consistently.** Record the divisor, basis, closure and replacement values.
5. **Compute direct and cross variograms in the transformed space.** Fit an LMC with positive semi-definite coefficient matrices.
6. **Cokrige or simulate in transformed space.**
7. **Back-transform** to compositions; ensure nonnegativity and the constant sum.
8. **Validate in both spaces:** transformed variograms and LMC; simplex constraints; reproduction of means, variances, correlations and geological relationships.
9. **Document** the transform, zeros, replacement, cokriging/simulation and back-transform.

## QC checklist

- [ ] The constant-sum constraint and scale are confirmed.
- [ ] Raw covariances/correlations were not interpreted as ordinary statistics.
- [ ] Zeros are classified as essential or rounded, and the treatment is documented.
- [ ] Essential zeros were not replaced with arbitrary small values.
- [ ] Rounded-zero replacement preserves ratios where required.
- [ ] The log-ratio transform and divisor/basis are recorded.
- [ ] CLR was not used with a standard LMC/cokriging without addressing singularity.
- [ ] Variograms and LMC are fitted in the transformed space.
- [ ] LMC coefficient matrices are positive semi-definite.
- [ ] Back-transformed results are nonnegative and sum to the constant.
- [ ] Back-transformation limitations for means and variances are stated.
- [ ] Simulation results are validated for covariance and simplex reproduction.
- [ ] Results are compared with an alternative transform or method.

## Red flags and stop conditions

Revisit the analysis when:

- raw compositional means, covariances or correlations are interpreted directly;
- one covariance in a row is not negative, suggesting the closure was not respected;
- CLR is used and the covariance singularity is ignored;
- zeros are replaced without classifying their origin;
- essential zeros are replaced with small positive values;
- rounded zeros are a large fraction and a simple replacement is used without testing;
- ALR uses different divisors across the data set;
- cokriging is performed on raw components;
- back-transformed means and variances are reported as if they were exact;
- simulated compositions violate nonnegativity or the constant sum;
- the transform or basis is not documented;
- no validation in the simplex is performed.

## Reporting

Record:

- components, scale and constant sum;
- subcompositions and amalgamations;
- zero classification and replacement method, including `δ` values or parametric model;
- transform (ALR, CLR, MLR, ILR), divisor or basis;
- variogram and LMC models in transformed space;
- cokriging or simulation method;
- back-transformation and any approximation;
- validation in transformed and simplex space;
- limitations and software.

## Related skills

Compositional data often need **Multivariate Data Imputation** for missing values and **Gaussian Transformation** before Gaussian methods. **PCA and MAF** and **PPMT** operate in real space and require a suitable log-ratio transform first. **Variography** and **Kriging** cover the LMC and cokriging machinery; **Conditional Simulation** covers simulation, and **Simulation Validation** the final checks. Where compositional transforms fit among the optional workflow steps is covered by **Resource Estimation Workflows**.

## References

- Manchuk, J.G. (2008). *Guide to Geostatistics with Compositional Data*. CCG Guidebook Series Vol. 7, Centre for Computational Geostatistics, University of Alberta.
- Aitchison, J. (1986). *The Statistical Analysis of Compositional Data*. Chapman and Hall.
- Pawlowsky-Glahn, V. and Olea, R.A. (2004). *Geostatistical Analysis of Compositional Data*. Oxford University Press.
- Egozcue, J.J., Pawlowsky-Glahn, V., Mateu-Figueras, G. and Barcelo-Vidal, C. (2003). Isometric logratio transformations for compositional data analysis. *Mathematical Geology*, 35(3), 279–300.
- Martin-Fernandez, J.A., Barcelo-Vidal, C. and Pawlowsky-Glahn, V. (2003). Dealing with zeros and missing values in compositional data sets using nonparametric imputation. *Mathematical Geology*, 35(3), 253–278.
- Walvoort, D.J.J. and de Gruijter, J.J. (2001). Compositional kriging: a spatial interpolation method for compositional data. *Mathematical Geology*, 33(8), 951–966.
