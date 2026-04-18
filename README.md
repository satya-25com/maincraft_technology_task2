# Titanic Data Analysis

A clean, modular Python project that explores survival patterns in the Titanic dataset.

## Project Structure

```
titanic-analysis/
├── data/                  # Raw dataset (train.csv)
├── notebooks/             # Jupyter notebook for step-by-step exploration
│   └── titanic_analysis.ipynb
├── src/
│   ├── data_cleaning.py   # Load and clean the dataset
│   ├── analysis.py        # Survival analysis functions
│   └── visualization.py   # Plot generation and saving
├── outputs/               # Generated charts (auto-created)
├── requirements.txt
└── README.md
```

## Steps Covered

1. **Load** — Read `data/train.csv` into a pandas DataFrame
2. **Clean** — Fill missing Age (median), fill missing Embarked (mode), drop Cabin
3. **Analyze** — Survival rates by gender, passenger class, and age group
4. **Visualize** — Bar charts and histograms saved to `outputs/`

## Key Findings

- Females survived at a much higher rate than males (~74% vs ~19%)
- First class passengers had the best survival odds (~63%)
- Children (under 18) had the highest survival rate among age groups

## Libraries Used

| Library | Purpose |
|---|---|
| pandas | Data loading and manipulation |
| numpy | Numerical operations |
| matplotlib | Base plotting |
| seaborn | Statistical visualizations |
| openpyxl | Reading the source Excel file |

## Getting Started

```bash
# Install dependencies
pip install -r requirements.txt

# Run the notebook
cd notebooks
jupyter notebook titanic_analysis.ipynb
```

Or run the analysis directly from the project root:

```python
from src.data_cleaning import load_data, clean_data, add_age_group
from src.analysis import survival_by_gender, survival_by_class, survival_by_age_group
from src.visualization import plot_survival_by_gender, plot_survival_by_class, plot_age_distribution, plot_survival_by_age_group

df = load_data('data/train.csv')
df = clean_data(df)
df = add_age_group(df)

gender_stats = survival_by_gender(df)
class_stats  = survival_by_class(df)
age_stats    = survival_by_age_group(df)

plot_survival_by_gender(gender_stats)
plot_survival_by_class(class_stats)
plot_age_distribution(df)
plot_survival_by_age_group(age_stats)
```
