# Hyperliquid Trader Behavior & Bitcoin Sentiment Analysis

## Overview
This project analyzes the relationship between Bitcoin market sentiment (using the Fear & Greed Index) and trader behavior/performance on Hyperliquid. The goal is to uncover patterns that could inform smarter trading strategies.

## Features
- Loads and cleans real-world trading and sentiment data
- Robust date parsing and alignment between datasets
- Automated data pipeline for repeatable analysis
- Merges trader and sentiment data for joint analysis
- Visualizes:
  - Trade Size vs. Sentiment Score (scatter plot)
  - Average Trade Size by Sentiment Classification (bar chart)
  - Average PnL by Sentiment Classification (bar chart)
  - Number of Trades by Sentiment Classification (bar chart)
- Summarizes key findings and actionable insights

## How to Use
1. Place your trader data CSV (e.g., `historical_data.csv`) and sentiment data CSV (e.g., `fear_greed_index.csv`) in the project folder.
2. Open `sentiment_trader_analysis.ipynb` in Jupyter Notebook or VS Code.
3. Run all cells from top to bottom.
4. Review the visualizations and summary at the end of the notebook.

## Requirements
- Python 3.8+
- pandas
- matplotlib
- seaborn
- (Optional) Jupyter Notebook or VS Code

Install dependencies with:
```bash
pip install pandas matplotlib seaborn
```

## Project Structure
```
.
├── historical_data.csv
├── fear_greed_index.csv
├── sentiment_trader_analysis.ipynb
└── README.md
```

## Key Insights
- The notebook provides visual and statistical analysis of how market sentiment influences trading behavior and outcomes.
- See the final summary cell in the notebook for main findings.

## License
MIT License

---

*Created by [Your Name], March 2026*
