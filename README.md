# Meridian Finance Tools

Standalone Streamlit apps for financial literacy workshops and self-guided practice. The collection covers budgeting, savings, compound interest, and comparing debt payoff strategies. Each Python file contains the inputs, calculations, and charts for one exercise.

## Screenshots

Captured from four of the apps running locally with Streamlit, using the inputs shown in each image.

![Compound interest visualizer with $1,000 to start, $150 a month, 7% for 20 years](docs/images/mer_ci.png)

1. **Savings inputs:** starting amount, monthly contribution and number of years.
2. **Rate inputs:** annual rate and compounding frequency (monthly, quarterly or annually).
3. **Summary:** final balance, total contributed and interest earned ($82,633.55 = $37,000 contributed + $45,633.55 interest).

![Debt payoff planner comparing snowball and avalanche for three debts and a $250 monthly budget](docs/images/mer_debt.png)

1. **Debts:** each debt's name, balance, APR and minimum payment.
2. **Plan settings:** total monthly budget, the strategy to use, and which outputs to show.
3. **Comparison:** both strategies are simulated month by month; here both finish in 13 months, and avalanche (highest APR first) pays $222.21 in interest against $291.12 for snowball.
4. **Monthly detail:** the simulation for the chosen strategy, one row per month with interest to date and each debt's balance and payment.

![SMART goal builder for a $1,200 laptop fund with a five month deadline](docs/images/mer_smart.png)

1. **Goal form:** name, reason, amount, starting balance, deadline, planned monthly contribution and optional yield.
2. **SMART summary:** the goal broken into Specific, Measurable and Time-bound lines, with months left to the deadline.
3. **Feasibility check:** $150 a month projects to about $851, so the app shows the $219.78 a month needed to hit $1,200.
4. **Milestones:** checkpoints at about one third, two thirds and the full amount.

![Debit vs. credit simulator with three purchases totalling $269](docs/images/mer_debit.png)

1. **Add a purchase:** each submit adds an item and amount to the session's list.
2. **Purchases list:** everything added so far.
3. **Credit cost:** the total carried for six months at 20% APR ($297.05).
4. **Debit cost:** the same purchases paid right away ($269.00).

To reproduce, run `python -m streamlit run app_compound_interest.py` (or `app_debt_strategies.py`, `app_smart_goal_builder.py`, `app_debit_vs_credit_simulator.py`) and enter the values shown. The deadline in the SMART example is the app's default of 180 days from the day it was run. The growth and payoff charts in these apps use matplotlib, which the install line below does not include, so the debt example shows the monthly table instead of the chart.

## Run locally

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install streamlit pandas
python -m streamlit run app_compound_interest.py
```

Replace the filename with another exercise, such as [the budget splitter](app_budget__503020.py), [debt payoff comparison](app_debt_strategies.py), or [savings goal tracker](app_savings_goal_tracker.py). Inputs are entered through the app for each exercise.
