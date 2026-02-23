# Bike-Renting-Demand-Forecast

## 📋 Overview

This two-phase project tackles a real-world urban mobility challenge: **optimizing bicycle distribution in a shared network** by combining machine learning predictions with mathematical optimization. The goal is to minimize operational costs while maximizing user satisfaction through data-driven decision-making.

### Phase I: Demand Forecasting
- Implemented and compared **ARIMA, Linear Regression, and Random Forest** models to predict hourly rental demand at a major Seoul bike-sharing hub
- Random Forest emerged as the most accurate predictor, capturing complex patterns in temporal data (time of day, seasonality, day of week)
- Validated models through cross-validation and hyperparameter tuning to prevent overfitting

### Phase II: Optimal Fleet Allocation (Current Phase)
- Developed a **mathematical optimization model** to translate demand forecasts into actionable bike distribution strategies
- Implemented the model using **PuLP** linear programming library
- Simulated realistic demand patterns using **multiple statistical distributions** (normal, exponential, lognormal, uniform, Poisson)
- Derived **station-specific allocation recommendations** through weighted average analysis

---

## 🧠 Key Features

- **Reproducible Demand Distribution**: A flexible function that allocates total daily demand across station pairs using various statistical distributions
- **Comprehensive Optimization Model**: 10 constraints ensuring realistic operational limits (station capacity, stockout prevention, redistribution balancing)
- **Cost-Aware Decision Making**: Balances procurement, stockout, time waste, and redistribution costs
- **Multi-Scenario Analysis**: Tests allocation strategies under different demand patterns to ensure robustness
- **Managerial Insights**: Translates daily optimization results into a single, implementable strategy using weighted averages

---

## 🏗️ Optimization Model Structure

### Objective Function
Minimize Z = Σ C_p·B(i) + Σ C_s(i)·S_sh(i,j) + Σ C_t(i)·O(i) + Σ C_r(i,j)·R_v(i,j)

### Key Constraints
1. **Station Capacity**: B(i) ≤ Q(i) ∀i
2. **Demand Balance**: D_bn(i,j) = D(i,j) - S_sh(i,j) ∀i,j; i≠j
3. **Stock Surplus**: S_sp(i) - Σ S_sh(i,j) = B(i) - Σ D(i,j) ∀i
4. **Overstock/Understock**: O(i) - U(i) = Q(i) - B(i) + Σ D_bn(i,j) - Σ D_bn(j,i) ∀i
5. **Demand Received**: Σ D_br(i,j) = U(i) ∀i
6. **Redistribution Flow**: Σ R_v(i,j) = R_in(i); Σ R_v(j,i) = R_out(i) ∀i
7. **Integer Non-negativity**: All variables ∈ ℤ⁺

### Decision Variables
| Variable | Description |
|----------|-------------|
| B(i) | Bikes at station i |
| S_sh(i,j) | Stock shortage from i to j |
| O(i) | Overstock at station i |
| D_bn(i,j) | Demand balance needed from i to j |
| S_sp(i) | Stock surplus at station i |
| U(i) | Understock at station i |
| D_br(i,j) | Demand balance received from i to j |
| R_in(i) | Redistribution in to station i |
| R_out(i) | Redistribution out from station i |
| R_v(i,j) | Redistribution volume from i to j |

---

## 📊 Results & Insights

The model was tested on **7 days of forecasted demand** across **15 stations** using 5 different demand distribution methods:

| Distribution | Station 1 | Station 2 | Station 3 | Station 4 | Station 5 | Station 6 | Station 7 | Station 8 | Station 9 | Station 10 | Station 11 | Station 12 | Station 13 | Station 14 | Station 15 |
|--------------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|-----------|------------|------------|------------|------------|------------|------------|
| Normal | 31 | 31 | 30 | 27 | 34 | 30 | 30 | 31 | 30 | 30 | 31 | 31 | 32 | 29 | 31 |
| Lognormal | 30 | 34 | 28 | 32 | 28 | 28 | 32 | 28 | 29 | 33 | 32 | 30 | 27 | 33 | 33 |
| Uniform | 34 | 27 | 25 | 35 | 29 | 30 | 29 | 30 | 31 | 33 | 29 | 32 | 27 | 31 | 29 |
| Exponential | 29 | 25 | 29 | 30 | 30 | 29 | 31 | 34 | 32 | 30 | 31 | 29 | 28 | 28 | 29 |
| Poisson | 33 | 30 | 28 | 29 | 30 | 29 | 30 | 32 | 30 | 32 | 29 | 31 | 30 | 30 | 32 |

**Key Findings:**
- Stations exhibit **consistent demand patterns** across distributions, identifying high-priority hubs
- **Exponential/Poisson distributions** show higher variability, accounting for sporadic demand spikes
- The model achieves **optimal solutions for all test days**, demonstrating robustness
- Weighted average approach provides **implementable, station-specific allocation numbers**

---

## 🛠️ Technologies Used

- **Python 3.8+**
- **PuLP** - Linear programming optimization
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical operations and random distributions
- **Random** - Stochastic parameter generation

---


