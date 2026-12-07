# Meridian Finance Tools

Standalone Streamlit apps for financial literacy workshops and self-guided practice. The collection covers budgeting, savings, compound interest, and comparing debt payoff strategies. Each Python file contains the inputs, calculations, and charts for one exercise.

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install streamlit pandas
python -m streamlit run app_compound_interest.py
```

Replace the filename with another exercise, such as [the budget splitter](app_budget__503020.py), [debt payoff comparison](app_debt_strategies.py), or [savings goal tracker](app_savings_goal_tracker.py). Inputs are entered through the app for each exercise.
