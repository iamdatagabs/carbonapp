# CarbonApp — Soil Spectroscopy Research Platform

A reproducible research codebase for near-infrared (NIR) soil spectroscopy, prediction of total organic carbon (TOC), exploratory nitrogen analysis, uncertainty estimation, spectral interpretability, compact model export and interactive vertical-profile exploration.

The original research notebooks and source data are preserved. The maintained scientific core is deployed from `main`; experimental changes should enter through focused branches and pull requests, with automated validation and scientific review before release.

**Research dashboard:** [GitHub Pages](https://iamdatagabs.github.io/carbonapp/) · **API documentation:** [Render](https://carbonapp-research-api.onrender.com/docs) · **Portfolio:** [Gabriel Passos](https://iamdatagabs.github.io/iamdatagabs/portfolio/)\n\n## Product applications (MVP)

The product foundation is being developed alongside the research core:
- **Web:** `apps/web/` — responsive field-capture console connected to Java API; `apps/frontend/` remains the research dashboard with vertical and categorical 3D profile exploration.
- **Backend:** `apps/backend/` — Java 21 / Spring Boot REST API, PostgreSQL persistence and versioned endpoints.
- **Android:** `apps/mobile/` — Kotlin + Jetpack Compose field-capture prototype.
- **Documentation index:** [docs/README.md](docs/README.md).
- **Architecture and roadmap:** [docs/application-architecture.md](docs/application-architecture.md).
- **API contract:** [docs/openapi-v1.yaml](docs/openapi-v1.yaml).

The first Android save action is an in-memory draft, not durable offline storage. The backend is a development scaffold and is not ready for public exposure: authentication, authorization, migration-managed schema and idempotent synchronization remain future work. The scientific Python package remains responsible for model training and inference.

## Reusable Python package

The scientific core is installable as the Python distribution `carbonapp-research-core` and exposes the `carbonapp` import namespace. A small public spectral-utilities API is available for wavelength-indexed NIR tables:

```python
from carbonapp.spectra import (
    spectral_columns,
    select_spectral_window,
    validate_spectral_matrix,
    wavelength_nm,
)

bands = spectral_columns(frame)
candidate = select_spectral_window(frame, 1440, 1488)
validate_spectral_matrix(candidate)
print(wavelength_nm("r1470"))  # 1470
```

The wavelength window is inclusive and returned in numeric wavelength order. The helpers reject duplicate wavelength aliases and non-finite spectral matrices. They do not infer units, perform calibration, or replace the study-specific validation protocol. Install locally with `pip install -e ".[dev,api]"`.

## Dataset and scientific scope

The initial static audit of `data/raw/[quad]base_nirs_refletancia.csv` recorded 266 rows, 275 NIR bands from 1,100 to 1,648 nm at 2 nm intervals, and no missing values in TOC or N. The physical depth intervals were confirmed as:

| Code | Depth (cm) | Thickness (cm) |
|---|---:|---:|
| A | 0–10 | 10 |
| B | 10–20 | 10 |
| C | 20–40 | 20 |
| D | 40–60 | 20 |
| E | 60–80 | 20 |
| F | 80–100 | 20 |
| G | 100–130 | 30 |
| H | 130–160 | 30 |
| I | 160–200 | 40 |

`Amostra` identifies the sampling point/plot; `Profundidade` identifies its layer. `Sample Number` is used as the default leakage-prevention group for repeated observations, pending confirmation of its laboratory meaning. For generalization to new sampling points, repeat evaluation grouped by `Amostra`.

**Scientific limitations:** TOC units and laboratory reference method must be verified against laboratory documentation. N is exploratory until its units, reference method and provenance are confirmed. A point-by-depth 3D plot is not a geographic soil volume: no geographic coordinates are currently available.

## Methodological transfer to biomedical spectroscopy

This project is an environmental NIR spectroscopy study, not a biomedical or rare-disease dataset. Its reusable methodological contributions include spectral preprocessing and validation, leakage-aware grouped evaluation, uncertainty estimation, feature stability, interpretability, and compact model export. These methods may inform future biomedical spectroscopy or metabolomics workflows, but any transfer requires new disease-specific samples, laboratory reference standards, analytical validation, and independent cohorts. No clinical or rare-disease performance is claimed here.

## Research core

| Module | Responsibility |
|---|---|
| `data.py`, `depth.py` | Schema validation, spectral-band discovery and authoritative 0–200 cm depth metadata |
| `statistics.py`, `experimental.py` | Descriptive statistics, data-structure audit and paired point-level comparisons |
| `evaluation.py`, `model_comparison.py` | Leakage-aware pipelines, grouped OOF comparison and nested grouped model selection |
| `uncertainty.py` | Group split-conformal prediction intervals |
| `interpretability.py` | Feature-selection stability, group-held-out permutation importance, optional SHAP and depth-stratified analysis |
| `stability.py` | Repeated grouped band-selection stability after training-only depth centering |
| `profile.py` | Point-aware profile aggregation, equal-point summaries and 3D-ready payload |
| `tinyml.py` | Linear ONNX export, dynamic INT8 quantization, prediction-drift comparison and host benchmarks |
| `api.py` | Optional FastAPI endpoints for metadata, dataset summary and vertical profiles |
| `apps/frontend/` | Static dashboard with vertical and categorical 3D Plotly visualizations |

## Methodological safeguards

- All learned preprocessing and feature selection are fitted inside training folds.
- Keep repeated `Sample Number` rows together to reduce leakage across scans/references.
- Use `Amostra` as the grouping unit for point-level transfer and paired depth inference, subject to the sampling design.
- Model ranking and explanations are not causal evidence. Adjacent NIR bands are collinear.
- Nested grouped CV estimates the model-selection procedure; retain an untouched external test where possible.
- Conformal coverage depends on exchangeability of independent groups. Spatial dependence or nested blocks require a higher-level grouping strategy.
- Quantization must be evaluated on held-out groups against both reference predictions and laboratory targets.
- Host latency and Python allocation measurements are not embedded-device RAM, flash, energy or latency claims.

## Local development and tests

```bash
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# macOS/Linux: source .venv/bin/activate
pip install -e ".[dev,api]"
pytest -q
```

The CI workflow installs `.[dev,api]` and runs the test suite on Python 3.10, 3.11 and 3.12. Optional explainability and TinyML dependencies are installed separately:

```bash
pip install -e ".[explainability]"
pip install -e ".[tinyml]"
```

## Run the research analyses

```python
from carbonapp.data import load_dataset
from carbonapp.model_comparison import nested_grouped_model_selection
from carbonapp.interpretability import (
    feature_selection_stability,
    grouped_permutation_importance,
    depth_stratified_importance,
)
from carbonapp.profile import build_profile_summary, build_profile_3d_payload

df = load_dataset("data/raw/[quad]base_nirs_refletancia.csv")
nested = nested_grouped_model_selection(
    df, target="TOC", group_column="Sample Number",
    outer_splits=5, inner_splits=4,
)
print(nested["metrics"])
stability = feature_selection_stability(df, target="TOC")
permutation = grouped_permutation_importance(df, target="TOC")
by_depth = depth_stratified_importance(df, target="TOC")
profile_summary = build_profile_summary(df, target="TOC")
profile_3d = build_profile_3d_payload(df, target="TOC")
```

Repeated within-depth band stability:
```bash
python scripts/run_band_stability.py --resamples 100 --seed 42
```
See [docs/band-stability-protocol.md](docs/band-stability-protocol.md).

## End-to-end reproducible run

Install the API and TinyML extras, then execute the full TOC workflow:

```bash
pip install -e ".[dev,api,tinyml]"
python scripts/run_research_pipeline.py --data "data/raw/[quad]base_nirs_refletancia.csv" --output reports/latest-run --seed 42 --splits 5
```

The runner writes a dataset hash manifest, nested grouped CV at reference and point levels, interpretability tables, conformal diagnostics, depth summaries, and a float-vs-INT8 ONNX comparison on held-out groups. It can be computationally demanding. See `docs/reproducible-run.md`.

## API and interactive dashboard

**Public read-only research API:** [https://carbonapp-research-api.onrender.com](https://carbonapp-research-api.onrender.com) · [Health](https://carbonapp-research-api.onrender.com/health) · [OpenAPI docs](https://carbonapp-research-api.onrender.com/docs).

The API is deployed on Render Free and may spin down after 15 minutes without traffic. The first request after inactivity can take about a minute. Its current public routes are read-only GET endpoints for depth metadata, dataset summaries and vertical-profile payloads. Do not add public write or personally identifiable data endpoints without authentication, authorization and security review.

The static research dashboard is published at [https://iamdatagabs.github.io/carbonapp/](https://iamdatagabs.github.io/carbonapp/) and is configured to call the API above. It provides a searchable point/layer catalog, multi-point vertical-profile comparison, CSV export and a categorical 3D point × depth view, with TOC/N target selection. These are exploratory views: the 3D display is not a georeferenced or interpolated soil volume. The Pages workflow publishes `apps/frontend/` whenever its files change; the repository-root `index.html` also redirects visitors to the dashboard as a fallback for root-based Pages configurations.

Install the Python API extra and start the research API locally:

```bash
pip install -e ".[api]"
uvicorn carbonapp.api:create_app --factory --reload
```

Serve `apps/frontend/index.html` over HTTP to open the dashboard. For a separate frontend origin, set `window.CARBONAPP_API_BASE` before `app.js` and configure the API allowlist.

The new Java API is a separate product backend:
```bash
docker compose up --build
```
See `apps/backend/README.md` and `apps/mobile/README.md`. Do not expose the development API publicly until authentication, authorization and production database migrations are implemented.

## TinyML workflow

The first ONNX export supports fitted linear pipelines (Huber, Elastic Net and Bayesian Ridge), folding feature selection and standardization into a single linear operator. Export, quantize and compare predictions on the same held-out spectra:

```python
from carbonapp.data import load_dataset, spectral_columns
from carbonapp.model_comparison import build_model_pipeline
from carbonapp.tinyml import (
    export_linear_pipeline_onnx, quantize_onnx_dynamic,
    compare_onnx_models, benchmark_onnx_model,
)
df = load_dataset("data/raw/[quad]base_nirs_refletancia.csv")
bands = spectral_columns(df)
model = build_model_pipeline("huber", k=40).fit(df[bands], df["TOC"])
export_linear_pipeline_onnx(model, bands, "models/onnx/toc_float.onnx")
quantize_onnx_dynamic("models/onnx/toc_float.onnx", "models/onnx/toc_int8.onnx")
drift = compare_onnx_models("models/onnx/toc_float.onnx", "models/onnx/toc_int8.onnx", df[bands].iloc[:20])
print(drift)
```

This snippet illustrates the API only; final artifacts must be trained under the grouped protocol and the comparison must use a held-out group set. See `docs/tinyml-protocol.md`.

## Repository structure

- `data/raw/`: original research data
- `docs/`: dissertation, audits, scientific protocols and product architecture
- `src/carbonapp/`: reusable scientific and API modules
- `apps/frontend/`: static interactive research dashboard
- `apps/web/`: responsive field-capture web MVP
- `apps/backend/`: Java Spring Boot product API
- `apps/mobile/`: Kotlin Android field-capture MVP
- `tests/`: automated tests
- `models/`, `reports/`, `experiments/`: reserved for versioned outputs and artifacts
- `notebooks/`: historical and exploratory notebooks

## Provenance and license

The original master's research is documented in `docs/Dissertacao.pdf`. Laboratory units, reference methods and sample identifier semantics should be cited from the corresponding original records before confirmatory claims are made. A repository license has not yet been specified; reuse and redistribution remain subject to applicable rights and permissions.


## Dashboard refresh

The public research dashboard now includes an explicit **Atualizar dados** control. It bypasses browser HTTP caching, clears the in-memory profile caches and reloads the selected target from the read-only API. The status line reports the local time of the latest successful dashboard load. The underlying research dataset remains the version configured on the API; this control does not imply a live sensor feed or automatically update laboratory measurements.
