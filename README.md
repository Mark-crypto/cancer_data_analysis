# Global Cancer Data Analysis

This project provides an exploratory data analysis (EDA) of global cancer statistics by country, integrating cancer incidence and mortality data with socioeconomic and development indicators from the World Bank. The analysis aims to uncover patterns, correlations and insights that can inform public health strategies and policy decisions.

## Contents
- `cancer.ipynb`: Jupyter notebook containing the full analysis, visualizations, and interpretations.
- `Global Cancer data by Country .csv`: Dataset with country-level cancer statistics (cases and mortality rates).
- `world_bank_development_indicators.csv`: Dataset with socioeconomic and development indicators for each country.

## Key Steps in the Analysis
1. **Data Loading and Cleaning**
   - Import and preview both datasets.
   - Clean and standardize country names for merging.
   - Select relevant columns and handle missing or inconsistent data.
2. **Data Merging**
   - Merge cancer statistics with development indicators for comprehensive analysis.
3. **Exploratory Data Analysis**
   - Identify countries with the highest and lowest cancer mortality rates.
   - Visualize relationships between cancer mortality and factors such as life expectancy, income inequality (Gini index), and population size.
   - Interpret findings with professional, data-driven commentary.
4. **Conclusions and Recommendations**
   - Summarize key insights from the analysis.
   - Provide actionable recommendations for improving cancer outcomes globally.

## How to Use This Project
1. **Open the Notebook**
   - Launch `cancer.ipynb` in Jupyter Notebook, JupyterLab or VS Code.
2. **Run the Analysis**
   - Execute cells sequentially to reproduce the analysis and visualizations.
   - Ensure required Python libraries are installed: `pandas`, `matplotlib`, `seaborn`.
3. **Review and Extend**
   - Review the interpretations and recommendations.
   - Adapt or extend the analysis for additional questions or datasets as needed.

## Requirements
- Python 3.x
- pandas
- matplotlib
- seaborn

Install dependencies with:
```
pip install pandas matplotlib seaborn
```

## Project Highlights
- Integrates multiple data sources for richer analysis.
- Provides clear, professional interpretations of statistical findings.
- Offers practical recommendations for public health and policy.

## License
This project is provided for educational and analytical purposes. Please cite data sources appropriately if using or sharing results.
