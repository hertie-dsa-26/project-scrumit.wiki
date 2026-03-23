# Style Guide Reference

**We follow PEP 8 – Style Guide for Python Code as the baseline.**

### Key principles:

* 4-space indentation
* try to use max line length: 88-100 characters (aligned with Black formatter)
* Use whitespace to separate logical sections
* Prefer explicit over implicit

### Formatting tools options to enforce consistency automatically:

* Black (code formatting)
* isort (import sorting)
* flake8 (linting)

These tools automate formatting. Adding Black is a big upgrade with minimal effort.

### Type hints & static typing

We should strive to make all new code use type hints. Annotate with var_name: var_type

Example:

This is especially important to find (silent) bugs early in our pipeline!

## Guidelines:

* Type all function inputs and outputs
* Use standard typing (List, Dict, Optional) where appropriate
* Avoid overly complex types unless necessary
* Optional: use mypy for static type checking

## General Coding Principles

* Write modular and readable code
* Prefer pure functions when possible (no side effects)
* Avoid duplicated logic (DRY principle)
* Keep functions small and focused (single responsibility)
* Avoid deeply nested logic (max ~2–3 levels)
* Fail fast: raise clear errors instead of silently continuing
* Use logging instead of print statements for debugging


### Naming Conventions

* Variables & Functions: `snake_case`
* Use descriptive names: `company_name` instead of `cn`

**Variable dictionary: we can start to work with a shared variable dictionary that must be maintained (e.g., CSV, Notion, or Markdown file).**

Each variable should include:

* Name
* Description
* Data type
* Allowed values / units
* Source

Rules:

* No variable should appear in the pipeline without being defined
* Naming must remain consistent across:
* data cleaning
* feature engineering
* modeling

This is one of the most important sections for the project. Most data bugs come from inconsistent feature definitions, not code errors.

### Data Cleaning Guidelines

* Never overwrite raw data
* All cleaning steps must be reproducible (no manual edits)
* Handle missing values explicitly (no silent drops)

Validate key assumptions:

* data types
* ranges
* duplicates

Good practice:

Create validation checks: `assert df["age"].min() >= 0`

### Feature Engineering Guidelines

* Avoid hardcoded transformations (use parameters/configs)
* Ensure features are reproducible in both training and inference
* Document feature logic clearly
* Avoid data leakage: no future information in training features

### Machine Learning Guidelines

Separate clearly:

* data preprocessing
* training
* evaluation
* prediction

Good practices: 

* Save models and transformations (e.g., scalers) together
* Use consistent evaluation metrics
* Log experiments (even minimally)

Reproducibility

* Fix random seeds (random state 42)
* Document model parameters

Baselines: Always implement a simple baseline model before complex ones; If you skip baselines, you lose the ability to tell whether your model is actually good or just complex.

### Flask Guidelines

Routes must remain thin and declarative
No data processing or ML logic inside routes
Routes should call a service/orchestration layer
Validate inputs at the API level
Return consistent response formats (e.g., JSON structure)

Example:

```
{
  "status": "success",
  "data": {...}
}
```

Recommended:

* Add simple unit tests for critical functions
* Test data transformations and model outputs
* Every module should have a clear purpose
* Complex functions should include docstrings:

```
def train_model(X: pd.DataFrame, y: pd.Series) -> Model:
    """
    Trains the prediction model.

    Args:
        X: Feature matrix
        y: Target variable

    Returns:
        Trained model
    """
```