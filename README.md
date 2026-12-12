# Geostatistics Skills for OpenCode

A collection of 23 agent skills for mineral resource estimation and geostatistics. Each skill is a single `SKILL.md` file that an AI agent loads on demand, giving it a structured workflow, definitions, QC checks, red flags and reporting requirements for one part of a resource study.

The set covers the chain from desurveying and compositing through variography, kriging, simulation, recoverable reserves and resource classification. A dedicated workflow skill selects the right combination for deterministic or probabilistic, univariate or multivariate, and categorical or continuous modelling.

No scripts, packages or dependencies. The skills are plain Markdown.

## Installation

Requirements: [OpenCode](https://opencode.ai) V2 and Git.

### Option 1 — Global, referenced in place (recommended)

Clone the repository to a stable location and point OpenCode at its skills directory. Updates are a single `git pull`.

```bash
git clone https://github.com/robertorolo/geostats-skills.git ~/.config/opencode/geostats-skills
```

Add the path to your global config at `~/.config/opencode/opencode.json` (create the file if it does not exist):

```jsonc
{
  "$schema": "https://opencode.ai/config.json",
  "skills": ["~/.config/opencode/geostats-skills/.opencode/skills"]
}
```

On Windows, the same `~` path works; the clone command in PowerShell is:

```powershell
git clone https://github.com/robertorolo/geostats-skills.git "$env:USERPROFILE\.config\opencode\geostats-skills"
```

### Option 2 — Global, copied into the skills directory

Use this if you prefer not to edit config. The skills become available in every project.

```bash
git clone https://github.com/robertorolo/geostats-skills.git /tmp/geostats-skills
mkdir -p ~/.config/opencode/skills
cp -R /tmp/geostats-skills/.opencode/skills/* ~/.config/opencode/skills/
```

PowerShell:

```powershell
git clone https://github.com/robertorolo/geostats-skills.git "$env:TEMP\geostats-skills"
New-Item -ItemType Directory -Force "$env:USERPROFILE\.config\opencode\skills" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\geostats-skills\.opencode\skills\*" "$env:USERPROFILE\.config\opencode\skills\"
```

### Option 3 — Project-local

Install into one repository only. OpenCode discovers `.opencode/skills` automatically from the project directory upward, with no config change.

```bash
git clone https://github.com/robertorolo/geostats-skills.git /tmp/geostats-skills
mkdir -p .opencode/skills
cp -R /tmp/geostats-skills/.opencode/skills/* .opencode/skills/
```

PowerShell:

```powershell
git clone https://github.com/robertorolo/geostats-skills.git "$env:TEMP\geostats-skills"
New-Item -ItemType Directory -Force ".opencode\skills" | Out-Null
Copy-Item -Recurse -Force "$env:TEMP\geostats-skills\.opencode\skills\*" ".opencode\skills\"
```

Project skills take precedence over global skills with the same ID. This is useful for pinning a modified version in one project.

### Verify

Start OpenCode and load a skill by ID:

```text
@resource-estimation-workflows
```

Or ask: "Load the variography skill and summarise its QC checklist." The agent should return the skill body. Skill IDs are the directory names and are case-sensitive, for example `kriging`, not `Kriging`.

To list what is installed, run `opencode` and ask which geostatistics skills are available, or inspect the directories:

```bash
ls ~/.config/opencode/skills
```

### Update

```bash
cd ~/.config/opencode/geostats-skills
git pull
```

If you installed by copying, repeat the copy command after pulling.

## Skills

### Workflow and data foundations

| ID | Purpose |
| --- | --- |
| [`resource-estimation-workflows`](.opencode/skills/resource-estimation-workflows/SKILL.md) | End-to-end deterministic and probabilistic workflows, univariate and multivariate, classical LMC or modern decorrelation, with optional imputation, unfolding, detrending, ratio transforms and categorical modelling |
| [`desurveying`](.opencode/skills/desurveying/SKILL.md) | Drillhole desurveying, trajectory validation and method choice |
| [`compositing`](.opencode/skills/compositing/SKILL.md) | Sample compositing, support and end-of-hole handling |
| [`block-model`](.opencode/skills/block-model/SKILL.md) | Block model framework, sub-blocking, rotation, null values and reconciliation |
| [`stationarity`](.opencode/skills/stationarity/SKILL.md) | Estimation domains and the decision of stationarity |
| [`declustering`](.opencode/skills/declustering/SKILL.md) | Representative global distributions from preferential sampling |

### Spatial analysis

| ID | Purpose |
| --- | --- |
| [`variography`](.opencode/skills/variography/SKILL.md) | Variograms, covariance models, anisotropy, cross-variograms and the LMC |
| [`locally-varying-anisotropy`](.opencode/skills/locally-varying-anisotropy/SKILL.md) | Non-stationary continuity and locally varying anisotropy |
| [`detrending`](.opencode/skills/detrending/SKILL.md) | Trend modelling, residual variography and GMM-SCT |

### Estimation

| ID | Purpose |
| --- | --- |
| [`kriging`](.opencode/skills/kriging/SKILL.md) | Simple, ordinary, block, universal, external drift and cokriging; search design and validation |

### Transforms and multivariate data

| ID | Purpose |
| --- | --- |
| [`gaussian-transformation`](.opencode/skills/gaussian-transformation/SKILL.md) | Normal scores, tails, ties and back-transformation |
| [`compositional-data`](.opencode/skills/compositional-data/SKILL.md) | Simplex geometry, ALR/CLR/MLR/ILR, zeros, compositional covariance and cokriging |
| [`pca-maf`](.opencode/skills/pca-maf/SKILL.md) | PCA, sphereing and min/max autocorrelation factors |
| [`ppmt`](.opencode/skills/ppmt/SKILL.md) | Projection pursuit multivariate transform |
| [`multivariate-data-imputation`](.opencode/skills/multivariate-data-imputation/SKILL.md) | Gaussian mixture imputation for heterotopic data |

### Simulation

| ID | Purpose |
| --- | --- |
| [`conditional-simulation`](.opencode/skills/conditional-simulation/SKILL.md) | SGS, turning bands, conditioning and multivariate cosimulation |
| [`simulation-validation`](.opencode/skills/simulation-validation/SKILL.md) | Data reproduction, histogram and variogram checks, swaths and reconciliation |
| [`truncated-gaussian-simulation`](.opencode/skills/truncated-gaussian-simulation/SKILL.md) | TGS, TPGS and hierarchical pluri-Gaussian categorical simulation |
| [`sequential-indicator-simulation`](.opencode/skills/sequential-indicator-simulation/SKILL.md) | SIS for categorical variables and facies |

### Recoverable reserves and local distributions

| ID | Purpose |
| --- | --- |
| [`uniform-conditioning`](.opencode/skills/uniform-conditioning/SKILL.md) | Uniform conditioning, LUC, Hermite anamorphosis and grade-tonnage curves |
| [`localization`](.opencode/skills/localization/SKILL.md) | Localizing probabilistic results into an SMU model |
| [`multigaussian-kriging`](.opencode/skills/multigaussian-kriging/SKILL.md) | Local grade distributions from normal scores |
| [`multiple-indicator-kriging`](.opencode/skills/multiple-indicator-kriging/SKILL.md) | MIK thresholds, indicator variograms, order corrections and SMU support |

## How to use the skills

For a new study, start with `resource-estimation-workflows`. It selects one of seven workflows and lists the skills needed at each stage:

- deterministic univariate;
- deterministic multivariate with LMC cokriging;
- deterministic multivariate with decorrelation;
- probabilistic univariate;
- probabilistic multivariate with LMC cosimulation;
- probabilistic multivariate with PPMT or another decorrelation transform;
- any of the above with categorical simulation.

Example prompts:

```text
Use resource-estimation-workflows to plan a probabilistic multivariate study
for Ni, Co, Fe and Mg in a lateritic nickel deposit. The data are heterotopic
and lithology is uncertain between drillholes.
```

```text
Load stationarity and variography. Review my domain decisions and tell me
whether the variograms are mixed across contacts.
```

```text
Load conditional-simulation and simulation-validation. Design a validation
plan for 100 SGS realizations of gold grade.
```

The agent loads only the skills it needs, so the full set does not consume context until used.

## Design principles

- **One skill, one subject.** Each directory contains one `SKILL.md` with a stable lowercase kebab-case ID.
- **Workflow first.** Every skill gives an ordered procedure, not just definitions.
- **QC and red flags.** Each skill lists the checks that must pass and the conditions that should stop the study.
- **Reporting.** Each skill records what must be documented for an audit trail.
- **No code.** The skills describe methods and decisions; they do not package software or hidden dependencies.
- **Cross-referenced.** Related skills are named so the agent can move between subjects without losing the thread.

## Repository structure

```text
geostats-skills/
└── .opencode/
    └── skills/
        ├── resource-estimation-workflows/
        │   └── SKILL.md
        ├── variography/
        │   └── SKILL.md
        └── ...
```

Each `SKILL.md` has YAML frontmatter with a display `name` and a `description` used for discovery. The directory name is the skill ID.

## Sources and attribution

The material distils established practice from:

- the CCG Guidebook Series, Centre for Computational Geostatistics, University of Alberta;
- Rossi, M.E. and Deutsch, C.V. (2014), *Mineral Resource Estimation*, Springer;
- Deutsch, C.V. (2023), The place of geostatistical simulation through the life cycle of a mineral deposit, *Minerals* 13(11), 1400;
- Rolo, R., Arief, J. and Yuminti, S. (2026), Probabilistic modeling of lateritic nickel mineral resources, *Minerals* 16(5), 551;
- Aitchison (1986), Pawlowsky-Glahn and Olea (2004), Barnett et al. (2016) and the other references cited inside each skill.

The text is an original synthesis. It does not reproduce figures or extended passages from the source works, and it is not endorsed by their authors or publishers.

## Disclaimer

This repository is educational material for geoscientists and engineers. It is not a substitute for a Qualified Person, site-specific geological judgement, or the requirements of JORC, NI 43-101, CIM or any other reporting code. Resource estimates based on these skills remain the responsibility of the practitioner and the qualified signatory.

## License

MIT. See [LICENSE](LICENSE). The referenced source works remain under their own copyright.
