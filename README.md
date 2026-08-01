# Fertilizer-Bench

<p align="center">
  <img src="https://img.shields.io/badge/status-concept%20%2F%20early%20development-orange" alt="Status: Early Development">
  <img src="https://img.shields.io/badge/Python-3.9%2B-blue" alt="Python 3.9+">
  <img src="https://img.shields.io/badge/License-Apache%202.0-green" alt="License: Apache 2.0">
</p>

<p align="center">
  <b>A benchmark for machine learning prediction of crop yield response to fertilizer inputs from soil baseline and management context</b>
</p>

---

## Overview

Fertilizer represents the largest variable input cost in most cropping systems and the primary driver of agricultural nutrient pollution. Yet no standardized benchmark exists for evaluating machine learning models on the core agronomic problem: **predicting how a specific crop responds to a specific fertilizer regime on a specific soil**. Existing yield prediction benchmarks treat fertilizer as a handful of scalar inputs and optimize for absolute yield accuracy. They do not test whether models can learn **dose-response relationships**, generalize across **fertilizer forms and timings**, or optimize for **nutrient use efficiency**.

**Fertilizer-Bench** is a proposed benchmark for predicting **yield response to fertilizer inputs** — defined as the yield under a given nutrient regime relative to an unfertilized or baseline control — as a function of pre-planting soil properties, crop type, climate context, and management protocol. The benchmark is designed to test prescription optimization: identifying which fertilizer type, rate, and timing maximizes yield or efficiency for a given soil-crop combination.

---

## Motivation

### The Agronomic Problem

Global nitrogen fertilizer application exceeds 100 million tonnes annually, with substantial fractions lost to the environment through leaching, volatilization, and runoff. Precision agriculture promises to reduce this waste by tailoring inputs to local conditions, but progress is hindered by:

- **No standardized response dataset** — Fertilizer trials are conducted by universities, extension services, and private companies using inconsistent protocols, making aggregation difficult
- **Yield prediction conflates soil quality with input efficacy** — A model trained to predict absolute yield learns that high-yielding fields receive more fertilizer (because farmers fertilize productive soils more intensively), not that fertilizer causes yield. The causal signal is the **response**, not the level
- **Form and timing are ignored** — Urea, ammonium nitrate, and coated urea have identical NPK labels but different nitrogen use efficiencies. Most benchmarks encode only total kg N/ha, discarding information relevant to precision management
- **No efficiency metric** — Optimizing yield alone encourages over-application. A benchmark that also evaluates **nitrogen use efficiency** or **partial factor productivity** aligns model incentives with sustainability goals

### Why Existing Benchmarks Are Insufficient

| Benchmark | Fertilizer Representation | Soil Baseline | Response vs. Absolute | Efficiency Metrics |
|-----------|--------------------------|---------------|----------------------|-------------------|
| **Wheat Yield Dataset** | Absent or aggregate | Present | Absolute yield only | None |
| **Crop Yield Prediction challenges** | N, P, K rates only | Present | Absolute yield only | None |
| **NASA Harvest / Satellite benchmarks** | Absent | Remote sensing proxy | Absolute yield only | None |
| **Single-region agronomic trials** | Varies by study | Varies | Response calculated ad hoc | Varies |

None provide a **multi-region, multi-crop benchmark** where each record links a **soil test**, a **specific fertilizer regime** (compound, rate, timing, placement), and a **yield response** relative to a control.

---

## Proposed Benchmark Design

### Task Definition

**Primary Task (Regression):**  
Given pre-planting soil test results, crop type, climate context, and a fertilizer regime (nutrient source, rate, timing, placement), predict the **yield response** — defined as the yield under the regime minus the yield of an unfertilized control from the same trial — or the absolute yield under the regime.

**Secondary Task (Efficiency Prediction):**  
Predict **nitrogen use efficiency (NUE)** or **partial factor productivity (PFP)** for the given regime, defined as yield per unit nutrient applied.

**Tertiary Task (Prescription Ranking):**  
Given soil-crop-context, rank a set of candidate fertilizer regimes by predicted yield response or efficiency.

### Dataset Requirements (Proposed)

| Criterion | Specification |
|-----------|---------------|
| **Unit of observation** | Experimental plot or field with paired fertilized and unfertilized treatments |
| **Soil baseline** | Pre-planting soil test: pH, organic matter, N, P, K, micronutrients, texture |
| **Fertilizer detail** | Nutrient source (compound name or type), N-P-K analysis, rate, application timing (growth stage), placement method (broadcast, banded, fertigation, foliar) |
| **Crop coverage** | Multiple staple crops (maize, wheat, rice, soybean) |
| **Regions** | Multiple soil-climate zones to test spatial generalization |
| **Temporal coverage** | Multiple growing seasons |
| **Yield measurement** | Grain yield from fertilized plot and paired control plot |
| **Derived targets** | Yield response, agronomic efficiency, NUE, PFP |
| **Splits** | Spatial split (unseen regions); temporal split (unseen years); soil-type holdout |

### Evaluation Protocol (Proposed)

| Metric | Purpose |
|--------|---------|
| **RMSE** | Accuracy of yield response prediction |
| **MAE** | Robustness to outliers |
| **R²** | Variance explained in response |
| **MAPE** | Interpretable percentage error |
| **NUE RMSE** | Accuracy of efficiency prediction |
| **Regret** | For prescription ranking: yield loss from selecting the model's top-ranked regime versus the true optimal regime |

**Cross-validation:** Fixed spatial split and temporal split. Random splits provided for diagnostics only.

### Planned Baselines

1. **Mitscherlich / linear-plateau agronomic model** — Classical dose-response function fitted per soil type
2. **Control mean baseline** — Predict zero response for all inputs
3. **Classical machine learning** — Random Forest, XGBoost on soil + fertilizer features
4. **Response-curve models** — Models that explicitly predict yield as a parametric function of input rate
5. **Multi-task models** — Joint prediction of yield and NUE

---

## Current Status

This repository is in **early development**. No stable dataset or working API is available yet.

| Component | Status |
|-----------|--------|
| Literature survey for paired fertilizer trial data | In progress |
| Data schema design | Proposed |
| Data loaders | Planned |
| Spatial / temporal / soil-type splitting | Planned |
| Control-mean baseline | Planned |
| Random Forest baseline | Planned |
| XGBoost baseline | Planned |
| Response-curve baseline | Planned |
| Leaderboard | Planned |

---

## Proposed Dataset Schema

```python
{
    "trial_id": str,                  # Unique trial identifier
    "plot_id": str,                   # Unique plot identifier
    "crop": str,                      # e.g., "maize", "wheat", "rice"
    "region": str,                    # Soil-climate zone or country
    "season_year": int,               # Growing season year
    "soil_test": {
        "ph": float,
        "organic_matter_pct": float,
        "nitrogen_mg_kg": float,
        "phosphorus_mg_kg": float,
        "potassium_mg_kg": float,
        "texture_class": str,         # e.g., "silty_loam"
    },
    "fertilizer_regime": {
        "compound": str,              # e.g., "urea", "ammonium_nitrate", "DAP"
        "n_rate_kg_ha": float,
        "p_rate_kg_ha": float,
        "k_rate_kg_ha": float,
        "application_timing": str,    # Growth stage or days after planting
        "placement": str,             # e.g., "broadcast", "banded", "fertigation"
    },
    "weather_summary": dict,          # Growing season precipitation, GDD
    "yield_fertilized": float,        # Yield under fertilized regime
    "yield_control": float,           # Yield of paired unfertilized control
    "yield_response": float,          # Target: yield_fertilized - yield_control
    "nue": float,                     # Nitrogen use efficiency (optional target)
    "source_doi": str,                # Literature provenance
}
```

*The above schema is a design target. The actual schema may evolve during data curation.*

---

## Installation (Proposed)

```bash
git clone https://github.com/your-org/Fertilizer-Bench.git
cd Fertilizer-Bench

python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate

pip install -r requirements.txt
pip install -e .
```

### Expected Dependencies

- Python ≥ 3.9
- pandas, numpy
- scikit-learn
- PyTorch (optional, for deep learning baselines)

---

## Usage (Illustrative)

The following examples illustrate the intended API. They are not guaranteed to run until the v0.1 release.

```python
from fertilizer_bench.datasets import ResponseDataset
from fertilizer_bench.models import ControlMeanBaseline
from fertilizer_bench.evaluation import BenchmarkEvaluator

dataset = ResponseDataset(split="spatial")
model = ControlMeanBaseline()

evaluator = BenchmarkEvaluator(model, dataset=dataset)
results = evaluator.run()
print(results)
```

```python
from fertilizer_bench.evaluation import BenchmarkEvaluator

evaluator = BenchmarkEvaluator(your_model, dataset="response_dev")
results = evaluator.run(folds=5)
```

---

## Repository Structure

```
Fertilizer-Bench/
├── fertilizer_bench/      # Main Python package (planned)
│   ├── datasets/          # Data loaders, splitters, preprocessors
│   ├── models/            # Baseline implementations
│   ├── features/          # Soil and fertilizer featurization
│   ├── evaluation/        # Metrics, cross-validation protocols
│   └── utils/             # Helper functions
├── data/
│   ├── raw/               # Raw trial data (with attribution)
│   └── processed/         # Cleaned, standardized datasets
├── experiments/           # Training scripts for baselines
├── tests/                 # Unit tests
├── notebooks/             # Exploratory data analysis
├── requirements.txt
├── setup.py
├── LICENSE
└── README.md
```

---

## Roadmap

| Milestone | Target | Deliverable |
|-----------|--------|-------------|
| **v0.1** | TBD | Frozen dataset for 2–3 crops across 2+ regions; control-mean + RF baselines; spatial and temporal splits |
| **v0.2** | TBD | Expanded crop and regional coverage; XGBoost and response-curve baselines; NUE prediction task |
| **v0.3** | TBD | Prescription ranking protocol; multi-task yield + efficiency models; public leaderboard |
| **v1.0** | TBD | Final dataset freeze; benchmark paper submission; community challenge |

---

## Citation

```bibtex
@software{fertilizer_bench,
  title = {Fertilizer-Bench: A Benchmark for Machine Learning Prediction of Crop Yield Response to Fertilizer Inputs},
  author = {TBD},
  year = {2026},
  url = {https://github.com/your-org/Fertilizer-Bench},
  note = {Concept and early development release}
}
```

---

## Contributing

We welcome contributions in:

- **Data curation:** Extraction of paired fertilized-control data from published field trials, with full DOI attribution
- **Soil standardization:** Harmonization of soil test methods and units across studies
- **Baselines:** Reference implementations of response-curve or multi-task models
- **Evaluation:** Metrics for prescription regret, nutrient use efficiency, and environmental loss

Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## License

This project is licensed under the Apache License 2.0. See [LICENSE](LICENSE) for details.

---

## Contact

- **Issues:** [GitHub Issues](https://github.com/your-org/Fertilizer-Bench/issues)
- **Discussions:** [GitHub Discussions](https://github.com/your-org/Fertilizer-Bench/discussions)

---

<p align="center">
  <i>This is a living research document. The benchmark design, dataset, and protocols are open to community feedback prior to the v0.1 freeze.</i>
</p>
```
