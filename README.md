# FoodSense

## Availability-Aware, Verification-Guided Counterfactual Food Recommendation System

FoodSense is a food recommendation system that starts with the meal a user actually plans to eat and the ingredients they actually have available.

Instead of simply recommending a completely different meal, FoodSense finds a small set of modifications that can make the planned meal better aligned with a user's health goal and life-stage safety requirements.

Every generated recommendation is then verified against a curated USDA FoodData Central database before it is presented to the user.

---

## Overview

FoodSense is designed around four stages:

1. **Prediction** — estimates meal suitability using a trained ML surrogate.
2. **Counterfactual Optimization** — searches for small modifications to the user's existing meal using only available foods.
3. **Recommendation Generation** — converts the optimized meal into a readable recommendation.
4. **Verification** — independently checks the final recommendation against USDA food data and safety rules.

The system is designed to work offline after setup and does not require an API key for its default recommendation pipeline.

---

## Key Features

### Availability-Aware Recommendations

FoodSense only searches over foods that are already present in the user's planned meal or pantry.

This prevents the optimizer from recommending unavailable ingredients.

### Modification-Based Recommendations

The system starts from the user's existing meal and searches for the smallest useful set of changes.

Possible modifications include:

- increasing or decreasing quantities
- removing an ingredient
- adding an available pantry ingredient
- changing the preparation form of an ingredient

### Health-Goal Personalization

FoodSense supports multiple health goals:

- Glycemic control
- Weight management
- Balanced nutrition

Goal-specific nutrient requirements are defined through configuration files.

### Age and Life-Stage Personalization

FoodSense supports:

- Toddler
- Adult
- Older adult

Safety rules include preparation-form restrictions and age-specific hazard handling.

For example, a whole grape may be unsafe for a toddler while a suitably quartered grape can be considered a safer form.

### Post-Generation Verification

Recommendations are independently verified after generation.

The verifier:

1. matches generated foods against the USDA database
2. recomputes nutrient values
3. compares generated and verified values
4. corrects mismatches where required
5. performs a final safety check

This separates recommendation generation from final verification.

---

# System Architecture

```text
                    User Meal + Pantry
                            |
                            v
                 +----------------------+
                 | Stage 1: Prediction  |
                 | ML Suitability Model |
                 +----------+-----------+
                            |
                            v
                 +----------------------+
                 | Stage 2: Counterfactual
                 | Optimization         |
                 +----------+-----------+
                            |
                            v
                 +----------------------+
                 | Stage 3: Recommendation
                 | Generation           |
                 +----------+-----------+
                            |
                            v
                 +----------------------+
                 | Stage 4: Verification|
                 | USDA + Safety Rules  |
                 +----------+-----------+
                            |
                            v
                  Verified Recommendation
```

---

# The Four Stages

## Stage 1 — Meal Suitability Prediction

The first stage uses a machine-learning surrogate model to estimate how suitable a meal is for a particular profile and health goal.

The model uses nutrient and meal-level features such as:

- Energy
- Protein
- Sodium
- Iron
- Calcium
- Fibre
- Vitamin C
- Sugars
- Macronutrient proportions
- Maximum item mass share
- Age group
- Health goal
- Health-related flags

FoodSense trains both:

- LightGBM
- XGBoost

The LightGBM model is used as the primary surrogate during the optimization pipeline.

The surrogate is used as a smooth optimization objective. Final validity and safety are determined separately by the rule engine and verification stage.

---

## Stage 2 — Counterfactual Optimization

The optimizer searches for a better version of the user's existing meal.

It operates over:

```text
(quantity in grams, preparation form)
```

for foods available in:

```text
planned meal ∪ pantry
```

Unavailable foods are therefore excluded from the search space.

The objective balances:

- meal suitability
- distance from the original meal
- number of edits
- hard safety constraints

The result is a counterfactual meal: a minimally modified version of the original meal that better satisfies the selected requirements.

The optimizer uses differential evolution for the main FoodSense method.

---

## Stage 3 — Recommendation Generation

The optimized food vector is converted into a human-readable recommendation.

FoodSense includes a deterministic offline `TemplateProvider`, so the normal pipeline does not require an external LLM or API key.

The recommendation explains:

- what should be added
- what should be removed
- what quantities should change
- what preparation form should be used
- why the modification was made

An optional LLM provider can be used for enhanced language generation, but it is not required for the offline demo.

---

## Stage 4 — Verification

The final recommendation is independently verified.

For each generated food, FoodSense:

1. matches it against the USDA database
2. recomputes nutrient values from the matched food
3. checks the generated values against the verified values
4. corrects mismatches beyond the configured tolerance
5. rechecks age and safety constraints

This provides a final verification layer between generated recommendations and the user.

---

# Dataset and Data Processing

FoodSense uses a curated food database built from USDA FoodData Central sources.

The processed database contains:

- **2,590 foods**
- **20 food categories**
- nutrient vectors used throughout the pipeline

The project also uses samples from:

- Food.com
- Nutrition5k

These datasets are used for meal reconstruction, model training, and evaluation.

The repository contains small committed samples so that the project can be run without downloading the complete external corpora.

Full raw datasets are not committed to the repository.

---

# Machine Learning

## Training Dataset

The current training pipeline creates:

- **24,000 training instances**
- **8,000 meals**
- **41 features**
- **19,200 training instances**
- **4,800 held-out instances**

Two models are trained:

### LightGBM

Food.com held-out performance:

```text
RMSE: 0.0576
R²:   0.8632
```

Nutrition5k evaluation:

```text
RMSE: 0.0577
R²:   0.8334
```

Grouped 5-fold cross-validation:

```text
RMSE: 0.0594 ± 0.0009
```

### XGBoost

Food.com held-out performance:

```text
RMSE: 0.0583
R²:   0.8598
```

Nutrition5k evaluation:

```text
RMSE: 0.0579
R²:   0.8321
```

The model training pipeline saves the trained model artifacts and evaluation metrics for later use by the application.

---

# Demo Scenarios

FoodSense includes three predefined scenarios.

## 1. Toddler Choking Safety

### Initial Meal

The meal contains whole grapes and whole peanuts, which present age-specific choking hazards.

### FoodSense Modification

The system:

- changes grapes to a safer quartered form
- removes whole peanuts
- adds ground chicken from the available pantry
- adjusts rice quantity

### Verified Result

```text
261 kcal
17 g protein
50 mg sodium
4.2 g fibre
1.6 mg iron
```

Stage 4 verification:

```text
3/3 foods matched
0 corrections
0 safety fixes
PASS
```

---

## 2. Older Adult Sodium Management

### Initial Meal

The meal contains canned soup and salted crackers.

Initial sodium:

```text
1413 mg
```

The configured per-meal sodium ceiling is:

```text
500 mg
```

### FoodSense Modification

The system removes the high-sodium items and uses available foods to construct a safer alternative.

### Verified Result

```text
323 kcal
21 g protein
492 mg sodium
5.9 g fibre
2.4 mg iron
```

Stage 4 verification:

```text
2/2 foods matched
0 corrections
0 safety fixes
PASS
```

The optimizer did not reach the internal 0.70 suitability target, so the system returned the best safe edit it found rather than claiming that the target had been achieved.

---

## 3. Adult Weight Management

### Initial Meal

The meal contains a burger, fries and cola.

Initial energy:

```text
621 kcal
```

### FoodSense Modification

The system:

- reduces the fries
- reduces the cola
- adds broccoli

### Verified Result

```text
477 kcal
25 g protein
525 mg sodium
8.2 g fibre
5.2 mg iron
```

Stage 4 verification:

```text
4/4 foods matched
0 corrections
0 safety fixes
PASS
```

The optimizer returned its best safe solution because the final rule score remained slightly below the 0.70 target.

---

# Current Demo Verification

The complete offline pipeline has been executed successfully.

The three scenarios completed with:

```text
All 3 scenarios completed and passed Stage-4 verification.
```

The tested pipeline therefore includes:

```text
Data generation
      ↓
Model training
      ↓
Counterfactual optimization
      ↓
Recommendation generation
      ↓
USDA verification
      ↓
Web application
```

---

# Project Structure

```text
FoodSense/
│
├── src/
│   └── foodsense/
│       ├── schemas.py
│       ├── data/
│       ├── constraints/
│       ├── stage1_prediction/
│       ├── stage2_optimizer/
│       ├── stage3_rag/
│       ├── stage4_verification/
│       ├── api/
│       ├── pipeline.py
│       └── cli.py
│
├── frontend/
│   └── React + Vite + Tailwind UI
│
├── configs/
│   ├── goals/
│   ├── age_groups/
│   └── pipeline.yaml
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── samples/
│
├── experiments/
├── results/
├── tests/
├── docs/
│
├── make.ps1
├── Makefile
├── requirements.txt
└── README.md
```

---

# Installation

## Requirements

For the backend:

```text
Python 3.11+
```

For the web interface:

```text
Node.js 18+
```

The project is designed to run locally and does not require an API key for the default offline pipeline.

---

# Running on Windows

The project includes `make.ps1` because GNU Make is not installed on Windows by default.

Open PowerShell in the root of the FoodSense repository.

## 1. Setup

```powershell
.\make.ps1 setup
```

Creates the Python virtual environment and installs the required dependencies.

## 2. Build the Food Database

```powershell
.\make.ps1 data
```

Downloads the required source data and builds the processed USDA food database and supporting samples.

## 3. Train the Model

```powershell
.\make.ps1 train
```

Builds the training set and trains the Stage-1 suitability models.

## 4. Run the Command-Line Demo

```powershell
.\make.ps1 demo
```

Runs all three predefined scenarios end-to-end.

## 5. Start the Web Application

```powershell
.\make.ps1 serve
```

Builds the frontend and starts the FoodSense API and web interface.

Open:

```text
http://127.0.0.1:8000
```

---

# Quick Start After Initial Setup

Once the environment, database and trained models already exist, you do not need to repeat the entire setup process every time.

To start the web application:

```powershell
.\make.ps1 serve
```

Then open:

```text
http://127.0.0.1:8000
```

Keep the terminal running while using the application.

---

# Command-Line Usage

FoodSense also provides a command-line interface.

Example:

```text
foodsense recommend --scenario toddler_choking
```

Run all demo scenarios:

```text
foodsense demo
```

Start the server directly:

```text
python -m foodsense.cli serve
```

Start the server without automatically opening the browser:

```text
python -m foodsense.cli serve --no-open
```

Specify a port:

```text
python -m foodsense.cli serve --no-open --port 8080
```

---

# Reproducibility

The project uses a fixed random seed:

```text
SEED = 42
```

The seed is used throughout the data sampling, training and optimization pipeline.

Results can be regenerated using the experiment scripts provided in the repository.

To regenerate the evaluation:

```text
make eval
```

To verify generated results:

```text
make verify-results
```

For a clean-clone verification, the repository can be set up with a new virtual environment and the complete test/demo pipeline can be executed.

---

# Testing

The project includes an automated test suite covering the major components of the pipeline.

The test suite checks functionality including:

- schemas
- data processing
- rule validation
- optimization
- recommendation generation
- verification
- API behavior
- CLI behavior
- end-to-end scenarios

The project has been successfully executed locally through all three demo scenarios and Stage 4 verification.

---

# Important Design Decisions

## Rules and ML Have Different Responsibilities

The rule engine is responsible for hard safety and compliance decisions.

The ML surrogate provides a smoother objective that the optimizer can search against.

This prevents the optimizer from treating its own learned model as the final authority.

The final decision is made using the rule engine and verification stage.

---

## Availability Is Enforced Structurally

FoodSense does not merely penalize unavailable foods.

Unavailable foods are excluded from the optimization search space.

This means the optimizer cannot select a food that is not in the planned meal or pantry.

---

## Safety Depends on Food Form

Safety is not always a property of an ingredient alone.

For example:

```text
Ingredient: Grapes

Unsafe form:
Whole

Safer form:
Quartered
```

FoodSense therefore represents a meal item using:

```text
(food_id, quantity_g, form)
```

This allows the optimizer to solve certain safety issues by changing the preparation form instead of completely removing the food.

---

# Evaluation Summary

FoodSense was evaluated against several counterfactual approaches over 300 sampled cases.

The evaluation compared:

- FoodSense-DE
- Wachter
- Wachter-style
- DiCE-random
- DiCE-genetic
- Greedy

For the FoodSense-DE method, the reported evaluation included:

```text
Validity:                  29%
Usable validity:           29%
Availability violations:   0%
Safety violations:         0%
Norm-L1:                   0.796
Edits per case:            3.03
```

A key property of the method is that it maintained:

```text
0% availability violations
0% safety violations
```

while actively modifying meals.

The evaluation also documents cases where the optimizer could not reach the target and deliberately reports those cases rather than excluding them.

---

# Known Limitations

FoodSense is a research/capstone prototype and has several limitations.

### Optimization Validity

The main FoodSense method does not achieve perfect validity across all evaluation cases.

Some meals remain below the target because the optimizer returns the best safe solution it can find.

### Demo Scenarios

Two of the three predefined scenarios do not reach the 0.70 target:

- `elderly_sodium`
- `adult_weight`

These cases are intentionally retained rather than hidden from the demo.

### LLM Providers

The default template provider is the path exercised by the offline demo.

External LLM providers are implemented but were not runtime-verified in the development environment because no live API key was available.

### Docker

Docker configuration is included in the project but is not part of the tested demo path.

The recommended demonstration path is the local `make.ps1 serve` workflow.

### Not a Clinical Tool

FoodSense is an academic research prototype.

Its recommendations should not be treated as medical or clinical advice.

---

# Technology Stack

## Backend

- Python
- FastAPI
- Pydantic
- LightGBM
- XGBoost
- scikit-learn
- SciPy
- SQLite
- PyArrow / Parquet

## Frontend

- React
- Vite
- Tailwind CSS
- Node.js

## Data

- USDA FoodData Central
- Food.com sample data
- Nutrition5k sample data

## Optimization

- Differential Evolution
- Counterfactual optimization
- Constraint-based safety handling

---

# Research Foundation

FoodSense extends the architecture of:

**MetaPlate — Arefeen, Johnston & Ghasemzadeh, IEEE Journal of Biomedical and Health Informatics, 2026.**

The project extends the underlying counterfactual recommendation approach through:

1. Availability-aware optimization
2. Modification-based meal editing
3. Post-generation verification
4. Generalized health goals
5. Age/life-stage personalization

---

# Data Sources

### USDA FoodData Central

Used as the primary source for the curated food and nutrient database.

### Food.com

Used for recipe and meal examples.

### Nutrition5k

Used as an additional evaluation corpus.

The project keeps small seeded samples in the repository so that the pipeline can be reproduced without requiring the full external datasets.

---

# Academic Project Information

**Course:** BCSE497J — PROJECT-I

**Institution:** Vellore Institute of Technology

**Project:** FoodSense

> Project information will be added here.

---

# Acknowledgements

FoodSense builds upon research, datasets and public guidance from:

- MetaPlate / Arefeen, Johnston & Ghasemzadeh
- USDA FoodData Central
- Food.com
- Nutrition5k
- NASEM Dietary Reference Intakes
- AAP / CDC guidance
- Dietary Guidelines for Americans
- American Heart Association
- ESPEN / ASPEN
- IDDSI

---

# License

The project code is released under the MIT License.

The datasets and external data sources remain subject to their respective upstream terms.

See `LICENSE` for the complete software license.

---

# Project Status

**Status: Demo-ready**

The current implementation successfully runs the complete offline pipeline:

```text
Input meal
    ↓
Meal suitability prediction
    ↓
Counterfactual optimization
    ↓
Natural-language recommendation
    ↓
USDA verification
    ↓
Verified meal
```

The web application is available locally through:

```text
http://127.0.0.1:8000
```

The three included demonstration scenarios have been executed successfully and passed Stage-4 verification.
