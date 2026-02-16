# Betting Analysis
 
Statistical analysis and exploratory data analysis (EDA) of online betting user behavior, including wagering patterns, bonus utilization, and profitability segmentation.
 
## Project Overview
 
This project analyzes a dataset of 15,000+ betting transactions from 500 users to uncover insights about user activity, payout ratios, bonus effectiveness, and revenue drivers. The analysis is accompanied by an interactive Power BI dashboard.
 
## Dataset
 
The dataset (`Dataset.xlsx`) contains the following fields:
 
| Field | Description |
|---|---|
| `user_id` | Unique user identifier |
| `date` | Transaction date |
| `ticket_count` | Number of bets placed |
| `stake_amount` | Total amount wagered |
| `win_amount` | Total winnings |
| `given_bonus_amount` | Bonus amount issued |
| `used_bonus_amount` | Bonus amount used |
| `bonus_win_amount` | Winnings from bonus bets |
| `Customer_age` | User age |
| `user_master.device_type` | Device type (android, iOS, desktop) |
| `user_master.register_date` | Registration date |
 
## Analysis Summary
 
- **Outlier Detection** -- Z-score analysis on win amounts identified 470 high-win outlier records
- **User Profitability** -- Top 10 most profitable users ranked by net profit (stake - winnings)
- **Segmentation** -- Users segmented by device type (android, iOS, desktop) and age group (18-24, 25-34, 35-44, 45-54, 55-64)
- **Payout Ratio Comparison** -- Highly active users (above median ticket count) vs. casual users show similar average payout ratios (~1.01)
- **Bonus Utilization** -- Per-user bonus usage rates and overall utilization breakdown
- **Bonus ROI** -- Return on investment analysis for bonus spending, broken down by device type
- **Temporal Patterns** -- Stake amounts analyzed by weekday and user registration month
 
## Files
 
| File | Description |
|---|---|
| `Statistical Analysis & EDA .ipynb` | Jupyter notebook with full analysis and visualizations |
| `BettingDashboard.pbix` | Power BI interactive dashboard |
 
## Tools & Libraries
 
- Python (pandas, NumPy, matplotlib, seaborn, SciPy)
- Jupyter Notebook
- Microsoft Power BI
 