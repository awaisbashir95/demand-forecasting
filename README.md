# Demand Forecasting – Supply Chain AI 

**Objective:** Demonstrate forecasting of product demand using time-series regression, relevant to optimizing inventory in supply chain management.

## 🚧 Dataset
- Synthetic dataset simulating daily demand for one product over a year
- Features: `date`, `day_of_week`, `promo_flag`, `prev_day_demand`, `demand`

## 🧪 Approach
1. Data preprocessing & feature engineering
2. Train/test split
3. Train models (Linear Regression, RandomForestRegressor)
4. Evaluate using RMSE and MAPE
5. Visualize predictions vs. actual demand

## 🛠️ Technologies
Python • pandas • numpy • scikit-learn • matplotlib • seaborn

## 📁 Demo File
- `notebook.ipynb`: Clean and documented Jupyter notebook with step-by-step modeling

## 🔍 Key Insights
- RandomForestRegressor outperformed Linear Regression (RMSE ~ X, MAPE ~ Y)
- Seasonal and promotional effects were captured by engineered features

## 🚩 How to Run
```bash
git clone https://github.com/awaisbashir95/demand-forecasting-supply-chain.git
cd demand-forecasting-supply-chain
pip install -r requirements.txt
jupyter notebook
