# 🚗 PakWheels Car Price Analysis

Statistical analysis of used car prices in Pakistan using PakWheels dataset.

## 📌 What This Project Does

- Cleans and preprocesses car listing data (price, mileage, engine, year)
- Tests whether Toyota mean price = 2,000,000 PKR (one-sample t-test)
- Compares Toyota vs Honda prices (two-sample Welch t-test)
- Groups cars by model year and tests price differences (Kruskal-Wallis)
- Analyzes effect of significance level (α = 0.05 vs α = 0.01)
- Computes correlations between price, mileage, engine capacity, model year
- Estimates Toyota price CI using bootstrapping (1000 samples)

## 📊 Dataset
`pakwheels.csv` — Used car listings with brand, price, mileage, engine, year, location

## 🛠️ How to Run
```bash
pip install pandas numpy matplotlib seaborn scipy
jupyter notebook Daniyal_ahmad_.ipynb
```
