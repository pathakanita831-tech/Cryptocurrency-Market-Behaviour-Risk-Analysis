# 📊 Cryptocurrency Market Behaviour & Risk Analysis (2025)

<div align="center">

[![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/downloads/)
[![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-2.0+-150458?style=for-the-badge&logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-1.24+-013243?style=for-the-badge&logo=numpy&logoColor=white)](https://numpy.org/)
[![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-1.3+-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

<br>

**A Comprehensive Data Analytics Study on the Top 100 Cryptocurrencies**

*Leveraging Python, Machine Learning, and Statistical Analysis for Market Insights*

[Overview](#-overview) •
[Features](#-features) •
[Dataset](#-dataset) •
[Installation](#-installation) •
[Usage](#-usage) •
[Results](#-key-findings--results)

---

<img src="https://img.shields.io/badge/Analysis%20Period-Dec%202024%20to%20Dec%202025-blue?style=flat-square" />
<img src="https://img.shields.io/badge/Data%20Points-33,000+-orange?style=flat-square" />
<img src="https://img.shields.io/badge/Cryptocurrencies-100-green?style=flat-square" />
<img src="https://img.shields.io/badge/Analysis%20Sections-30-purple?style=flat-square" />

</div>

---

## 📖 Overview

### Executive Summary

This project presents an **enterprise-grade analytical framework** for understanding cryptocurrency market dynamics, risk characteristics, and predictive patterns. Through rigorous statistical analysis and machine learning techniques, we examine the behavior of the **top 100 cryptocurrencies** over a comprehensive 13-month period from **December 2024 to December 2025**.

The analysis encompasses **33,000+ daily observations** across multiple dimensions including price movements, volatility patterns, trading volumes, market correlations, and regime shifts—providing actionable intelligence for investment decision-making.

### 🎯 Project Objectives

| Objective | Description | Outcome |
|-----------|-------------|---------|
| **Market Understanding** | Analyze price dynamics and return distributions | Comprehensive market characterization |
| **Risk Quantification** | Measure volatility, drawdowns, and tail risks | Risk metrics dashboard |
| **Pattern Discovery** | Identify seasonal, momentum, and regime patterns | Tradeable insights |
| **Predictive Modeling** | Build ML models for price direction forecasting | Classification models |
| **Portfolio Optimization** | Develop diversification and allocation strategies | Portfolio recommendations |

### 🌐 Why Cryptocurrency Analysis Matters

The cryptocurrency market has undergone a remarkable transformation, evolving from a niche technological experiment to a **$2+ trillion asset class** that demands serious analytical attention.

<details>
<summary><b>📈 Market Characteristics (Click to expand)</b></summary>

#### Unique Properties of Crypto Markets

| Characteristic | Traditional Markets | Cryptocurrency Markets |
|----------------|--------------------|-----------------------|
| **Trading Hours** | Limited (9:30 AM - 4:00 PM) | 24/7/365 continuous |
| **Settlement** | T+2 days | Near-instant |
| **Volatility** | 1-2% daily typical | 5-20% daily common |
| **Accessibility** | Broker required | Direct access |
| **Regulation** | Heavily regulated | Evolving framework |
| **Market Makers** | Institutional | Mixed participants |
| **Correlation** | Moderate to markets | Unique dynamics |

#### Implications for Analysis

1. **Continuous Data Streams** — No gaps for weekends/holidays requiring special handling
2. **Fat-Tailed Distributions** — Returns deviate significantly from normal distribution
3. **Regime Switching** — Markets alternate between bull, bear, and consolidation phases
4. **Cross-Asset Contagion** — High correlation during stress events
5. **Liquidity Fragmentation** — Multiple exchanges with varying depths

</details>

---

## ✨ Features

### 📊 Comprehensive 30-Section Analysis Framework

The notebook is structured into **5 major parts** containing **30 analytical sections**, each building upon previous insights to create a complete market understanding.

<details>
<summary><b>📘 Part I: Data Foundation (Sections 1-5)</b></summary>

#### Section 1: Market Background and Study Motivation
- Historical context of cryptocurrency evolution
- Market size and growth trajectory analysis
- Key stakeholder identification and use cases
- Research questions and hypothesis formulation

#### Section 2: Analysis Environment and Reproducibility
- Python environment configuration
- Library version management
- Random seed setting for reproducibility
- Visualization style standardization
- Parameter definitions (rolling windows, return calculations)

#### Section 3: Dataset Loading and Initial Inspection
- Multi-file data loading strategy
- Schema validation and type checking
- Dimension analysis (rows, columns, memory)
- Initial data preview and sampling

#### Section 4: Data Quality Assessment
- Missing value detection and visualization
- Outlier identification using statistical methods
- Data type validation and correction
- Duplicate record handling
- Temporal consistency checks

#### Section 5: Time Alignment and Calendar Effects
- Date parsing and timezone handling
- Trading day alignment across assets
- Weekend and holiday pattern analysis
- Time series completeness validation

</details>

<details>
<summary><b>📗 Part II: Descriptive Analytics (Sections 6-12)</b></summary>

#### Section 6: Summary Statistics and Market Snapshot
- Central tendency measures (mean, median, mode)
- Dispersion metrics (std, variance, range, IQR)
- Shape statistics (skewness, kurtosis)
- Percentile analysis (1st, 5th, 25th, 75th, 95th, 99th)

#### Section 7: Price and Return Distributions
- Histogram analysis with kernel density estimation
- Q-Q plots for normality assessment
- Jarque-Bera and Shapiro-Wilk tests
- Log return vs simple return comparison
- Distribution fitting (Normal, Student-t, Stable)

#### Section 8: Price Behavior Over Time
- Time series decomposition (trend, seasonality, residual)
- Moving average analysis (7-day, 30-day, 100-day)
- Price level visualization by asset
- Trend strength quantification

#### Section 9: Volatility Structure Analysis
- Historical volatility calculation
- Rolling volatility windows (7, 14, 30, 60, 90 days)
- Volatility clustering identification
- GARCH-style volatility patterns
- Cross-sectional volatility comparison

#### Section 10: Trading Volume and Liquidity
- Volume distribution analysis
- Volume-price relationship exploration
- Liquidity metrics by market cap tier
- Abnormal volume detection
- Volume trend analysis

#### Section 11: Market Capitalization Evolution
- Market cap distribution over time
- Dominance metrics (BTC, ETH, others)
- Market cap tier classification
- Rank stability analysis
- New entrant and exit patterns

#### Section 12: Cross-Asset Correlation Analysis
- Pairwise correlation matrices
- Rolling correlation dynamics
- Correlation clustering (hierarchical)
- Lead-lag relationship identification
- Diversification opportunity mapping

</details>

<details>
<summary><b>📙 Part III: Advanced Market Analytics (Sections 13-23)</b></summary>

#### Section 13: Seasonal and Calendar Effects
- Day-of-week return patterns
- Month-of-year seasonality
- End-of-month effects
- Holiday period analysis
- Statistical significance testing

#### Section 14: Performance Ranking
- Absolute return rankings
- Risk-adjusted return rankings
- Consistency metrics
- Performance persistence analysis
- Winner/loser classification

#### Section 15: Risk Profiling Across Assets
- Value at Risk (VaR) calculations
- Conditional VaR (CVaR/Expected Shortfall)
- Risk category classification
- Risk-return scatter analysis
- Efficient frontier approximation

#### Section 16: Market Cap Tier Behavior
- Large-cap vs mid-cap vs small-cap dynamics
- Tier-specific return characteristics
- Volatility by market cap segment
- Correlation within and across tiers
- Tier rotation analysis

#### Section 17: Momentum and Trend Persistence
- Momentum factor construction
- Trend following signals
- Mean reversion testing
- Autocorrelation analysis
- Momentum crash analysis

#### Section 18: Technical Indicator Effectiveness
- Moving average crossover signals
- RSI overbought/oversold analysis
- Bollinger Band breakout testing
- MACD signal evaluation
- Indicator combination strategies

#### Section 19: Drawdown and Recovery Analysis
- Maximum drawdown calculation
- Drawdown duration analysis
- Recovery time distribution
- Underwater equity curves
- Drawdown clustering

#### Section 20: Extreme Event Behavior
- Tail risk quantification
- Black swan event identification
- Fat tail modeling
- Extreme value theory application
- Crisis period analysis

#### Section 21: Volume-Return Interaction
- Volume-return contemporaneous relationship
- Volume as return predictor
- Abnormal volume events
- Volume-volatility nexus
- Smart money flow indicators

#### Section 22: Market Regime Identification
- Hidden regime detection
- Bull/bear/sideways classification
- Regime transition probabilities
- Regime-dependent statistics
- Regime prediction signals

#### Section 23: Cluster Analysis of Cryptocurrencies
- Feature-based clustering
- Behavioral group identification
- Cluster stability analysis
- Representative asset selection
- Cluster evolution over time

</details>

<details>
<summary><b>📕 Part IV: Predictive Modeling (Sections 24-27)</b></summary>

#### Section 24: Feature Engineering
- Technical indicator features
- Statistical moment features
- Lagged return features
- Volume-based features
- Cross-sectional features
- Feature importance ranking

#### Section 25: Predictive Modeling (Price Direction)
- Binary classification problem setup
- Train/validation/test split strategy
- Random Forest classifier implementation
- Hyperparameter tuning
- Cross-validation analysis
- Performance metrics (Accuracy, Precision, Recall, F1, AUC-ROC)

#### Section 26: Time-Series Forecasting
- Univariate forecasting approaches
- Multi-step ahead prediction
- Forecast error analysis
- Confidence interval estimation
- Model comparison and selection

#### Section 27: Trading Strategy Backtesting
- Signal generation rules
- Position sizing logic
- Transaction cost modeling
- Performance attribution
- Risk-adjusted return analysis
- Strategy comparison

</details>

<details>
<summary><b>📓 Part V: Portfolio & Risk Management (Sections 28-30)</b></summary>

#### Section 28: Portfolio Construction and Diversification
- Mean-variance optimization
- Risk parity approach
- Equal weight baseline
- Correlation-based allocation
- Rebalancing frequency analysis

#### Section 29: Risk Management Metrics
- Portfolio VaR and CVaR
- Stress testing scenarios
- Concentration risk analysis
- Liquidity risk assessment
- Dynamic risk budgeting

#### Section 30: Final Insights and Recommendations
- Key findings synthesis
- Actionable investment insights
- Risk warnings and caveats
- Future research directions
- Methodology limitations

</details>

---

## 📁 Dataset

### 🔗 Data Source

| Attribute | Details |
|-----------|---------|
| **Platform** | [Kaggle](https://www.kaggle.com/datasets/mihikaajayjadhav/top-100-cryptocurrencies-daily-price-data-2025) |
| **Original API** | [CoinGecko](https://www.coingecko.com/) |
| **Coverage** | Top 100 cryptocurrencies by market capitalization |
| **Time Period** | December 4, 2024 — December 3, 2025 |
| **Frequency** | Daily observations |
| **Total Records** | 33,366+ daily price records |

### 📊 Dataset Files

<table>
<tr>
<th>File</th>
<th>Description</th>
<th>Dimensions</th>
<th>Key Variables</th>
</tr>
<tr>
<td><code>crypto_historical_365days.csv</code></td>
<td>Daily price, volume, and derived metrics for each cryptocurrency</td>
<td>33,366 rows × 15 columns</td>
<td>price, volume, market_cap, daily_return, volatility</td>
</tr>
<tr>
<td><code>crypto_monthly_summary.csv</code></td>
<td>Monthly aggregated statistics across all assets</td>
<td>13 rows × 4 columns</td>
<td>avg_price, total_volume, avg_daily_return</td>
</tr>
<tr>
<td><code>crypto_yearly_performance.csv</code></td>
<td>Annual performance metrics per cryptocurrency</td>
<td>91 rows × 6 columns</td>
<td>start_price, end_price, total_return</td>
</tr>
</table>

### 📋 Data Dictionary

#### Daily Historical Data (`crypto_historical_365days.csv`)

| Column | Data Type | Description | Example |
|--------|-----------|-------------|---------|
| `coin_id` | string | Unique identifier from CoinGecko | `bitcoin` |
| `coin_name` | string | Full cryptocurrency name | `Bitcoin` |
| `symbol` | string | Trading ticker symbol | `BTC` |
| `market_cap_rank` | integer | Ranking by market capitalization | `1` |
| `timestamp` | datetime | Observation timestamp | `2024-12-04 00:00:00` |
| `date` | date | Trading date | `2024-12-04` |
| `price` | float | Price in USD | `96031.63` |
| `market_cap` | float | Total market capitalization (USD) | `1.9T` |
| `volume` | float | 24-hour trading volume (USD) | `1.18B` |
| `daily_return` | float | Percentage daily return | `5.82` |
| `price_ma7` | float | 7-day simple moving average | `94500.25` |
| `price_ma30` | float | 30-day simple moving average | `89000.50` |
| `volatility_7d` | float | 7-day rolling volatility (%) | `6.15` |
| `cumulative_return` | float | Return since observation start | `16.48` |
| `month` | string | Year-month identifier | `2024-12` |

#### Monthly Summary Data (`crypto_monthly_summary.csv`)

| Column | Data Type | Description |
|--------|-----------|-------------|
| `month` | string | Year-month period (YYYY-MM) |
| `avg_price` | float | Average price across all assets |
| `total_volume` | float | Sum of 24h volumes |
| `avg_daily_return` | float | Mean daily return |

#### Yearly Performance Data (`crypto_yearly_performance.csv`)

| Column | Data Type | Description |
|--------|-----------|-------------|
| `coin_id` | string | Cryptocurrency identifier |
| `coin_name` | string | Full name |
| `symbol` | string | Ticker symbol |
| `start_price` | float | Price at period start |
| `end_price` | float | Price at period end |
| `total_return` | float | Percentage return over period |

---

## 📂 Project Structure

```
crypto/
│
├── 📓 Cryptocurrency_Market_Analysis.ipynb   # Main Jupyter Notebook (76 cells)
│   │
│   ├── 📘 Part I: Data Foundation           # Sections 1-5
│   │   ├── Market Background
│   │   ├── Environment Setup
│   │   ├── Data Loading
│   │   ├── Quality Assessment
│   │   └── Time Alignment
│   │
│   ├── 📗 Part II: Descriptive Analytics    # Sections 6-12
│   │   ├── Summary Statistics
│   │   ├── Return Distributions
│   │   ├── Price Behavior
│   │   ├── Volatility Analysis
│   │   ├── Volume & Liquidity
│   │   ├── Market Cap Evolution
│   │   └── Correlation Analysis
│   │
│   ├── 📙 Part III: Advanced Analytics      # Sections 13-23
│   │   ├── Calendar Effects
│   │   ├── Performance Ranking
│   │   ├── Risk Profiling
│   │   ├── Market Cap Tiers
│   │   ├── Momentum Analysis
│   │   ├── Technical Indicators
│   │   ├── Drawdown Analysis
│   │   ├── Extreme Events
│   │   ├── Volume-Return Nexus
│   │   ├── Regime Detection
│   │   └── Cluster Analysis
│   │
│   ├── 📕 Part IV: Predictive Modeling      # Sections 24-27
│   │   ├── Feature Engineering
│   │   ├── ML Classification
│   │   ├── Time-Series Forecast
│   │   └── Strategy Backtesting
│   │
│   └── 📓 Part V: Portfolio Management      # Sections 28-30
│       ├── Portfolio Construction
│       ├── Risk Metrics
│       └── Final Insights
│
├── 📊 Data Files/
│   ├── crypto_historical_365days.csv        # Daily price data (~33K records)
│   ├── crypto_monthly_summary.csv           # Monthly aggregates (13 records)
│   └── crypto_yearly_performance.csv        # Annual performance (91 records)
│
└── 📄 README.md                             # Project documentation (this file)
```

---

## 🚀 Installation

### System Requirements

| Component | Minimum | Recommended |
|-----------|---------|-------------|
| **Python** | 3.8+ | 3.10+ |
| **RAM** | 4 GB | 8 GB+ |
| **Storage** | 500 MB | 1 GB |
| **OS** | Windows/macOS/Linux | Any |

### Prerequisites

Ensure you have the following installed:
- Python 3.8 or higher
- pip (Python package installer)
- Jupyter Notebook or JupyterLab
- Git (optional, for cloning)

### Step-by-Step Installation

#### Option 1: Using pip (Recommended)

```bash
# 1. Clone the repository
git clone https://github.com/yourusername/crypto-market-analysis.git
cd crypto-market-analysis

# 2. Create virtual environment
python -m venv venv

# 3. Activate virtual environment
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate

# 4. Upgrade pip
pip install --upgrade pip

# 5. Install required packages
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
```

#### Option 2: Using Conda

```bash
# 1. Create conda environment
conda create -n crypto-analysis python=3.10

# 2. Activate environment
conda activate crypto-analysis

# 3. Install packages
conda install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
```

#### Option 3: Using requirements.txt

```bash
# Create requirements.txt with the following content:
pip install -r requirements.txt
```

**requirements.txt:**
```
pandas>=2.0.0
numpy>=1.24.0
matplotlib>=3.7.0
seaborn>=0.12.0
scipy>=1.10.0
scikit-learn>=1.3.0
jupyter>=1.0.0
```

### 📦 Required Libraries

| Library | Version | Purpose |
|---------|---------|---------|
| `pandas` | ≥2.0.0 | Data manipulation and analysis |
| `numpy` | ≥1.24.0 | Numerical computing |
| `matplotlib` | ≥3.7.0 | Data visualization |
| `seaborn` | ≥0.12.0 | Statistical graphics |
| `scipy` | ≥1.10.0 | Statistical analysis |
| `scikit-learn` | ≥1.3.0 | Machine learning |
| `jupyter` | ≥1.0.0 | Interactive notebooks |

---

## 💻 Usage

### Running the Analysis

#### Method 1: Jupyter Notebook (Interactive)

```bash
# Launch Jupyter Notebook
jupyter notebook

# Navigate to Cryptocurrency_Market_Analysis.ipynb
# Run cells sequentially using Shift+Enter
```

#### Method 2: JupyterLab (Modern Interface)

```bash
# Launch JupyterLab
jupyter lab

# Open the notebook from the file browser
```

#### Method 3: VS Code

1. Install the Jupyter extension for VS Code
2. Open `Cryptocurrency_Market_Analysis.ipynb`
3. Select Python kernel
4. Run cells using the play button or Shift+Enter

### Execution Guide

```
📌 Recommended Execution Order:
   
   1. Run Section 2 first (Environment Setup)
      └── Imports all libraries and sets configurations
   
   2. Run Section 3 (Data Loading)
      └── Loads all three CSV files
   
   3. Run remaining sections sequentially
      └── Each section builds on previous outputs
   
   ⏱️ Estimated Total Runtime: 15-30 minutes
```

### Customization Options

```python
# Modify rolling window parameters (in Section 2)
SHORT_WINDOW = 7    # Days for short-term analysis
MEDIUM_WINDOW = 30  # Days for medium-term analysis
LONG_WINDOW = 100   # Days for long-term analysis

# Adjust visualization settings
plt.rcParams['figure.figsize'] = (14, 7)  # Larger plots
plt.rcParams['font.size'] = 12            # Larger fonts

# Filter specific cryptocurrencies
selected_coins = ['bitcoin', 'ethereum', 'solana', 'cardano']
df_filtered = df_daily[df_daily['coin_id'].isin(selected_coins)]
```

---

## 📈 Key Findings & Results

### 🏆 Top Performing Cryptocurrencies (2025)

<table>
<tr>
<th>Rank</th>
<th>Cryptocurrency</th>
<th>Symbol</th>
<th>Start Price</th>
<th>End Price</th>
<th>Total Return</th>
</tr>
<tr style="background-color: #d4edda;">
<td>🥇 1</td>
<td>MemeCore</td>
<td>M</td>
<td>$0.06</td>
<td>$1.32</td>
<td><b>+2,179.51%</b></td>
</tr>
<tr style="background-color: #d4edda;">
<td>🥈 2</td>
<td>Zcash</td>
<td>ZEC</td>
<td>$73.81</td>
<td>$369.82</td>
<td><b>+401.04%</b></td>
</tr>
<tr style="background-color: #d4edda;">
<td>🥉 3</td>
<td>Hyperliquid</td>
<td>HYPE</td>
<td>$11.17</td>
<td>$34.17</td>
<td><b>+205.97%</b></td>
</tr>
<tr>
<td>4</td>
<td>Rain</td>
<td>RAIN</td>
<td>$0.004</td>
<td>$0.01</td>
<td>+202.06%</td>
</tr>
<tr>
<td>5</td>
<td>WhiteBIT Coin</td>
<td>WBT</td>
<td>$23.44</td>
<td>$62.38</td>
<td>+166.16%</td>
</tr>
<tr>
<td>6</td>
<td>Bitget Token</td>
<td>BGB</td>
<td>$1.60</td>
<td>$3.59</td>
<td>+123.80%</td>
</tr>
<tr>
<td>7</td>
<td>Monero</td>
<td>XMR</td>
<td>$200.94</td>
<td>$408.36</td>
<td>+103.22%</td>
</tr>
<tr>
<td>8</td>
<td>OKB</td>
<td>OKB</td>
<td>$63.10</td>
<td>$105.44</td>
<td>+67.11%</td>
</tr>
<tr>
<td>9</td>
<td>PAX Gold</td>
<td>PAXG</td>
<td>$2,639.36</td>
<td>$4,211.85</td>
<td>+59.58%</td>
</tr>
<tr>
<td>10</td>
<td>Tether Gold</td>
<td>XAUT</td>
<td>$2,644.30</td>
<td>$4,202.29</td>
<td>+58.92%</td>
</tr>
</table>

### 📉 Underperforming Cryptocurrencies (2025)

<table>
<tr>
<th>Rank</th>
<th>Cryptocurrency</th>
<th>Symbol</th>
<th>Start Price</th>
<th>End Price</th>
<th>Total Return</th>
</tr>
<tr style="background-color: #f8d7da;">
<td>91</td>
<td>Aptos</td>
<td>APT</td>
<td>$14.53</td>
<td>$2.00</td>
<td><b>-86.26%</b></td>
</tr>
<tr style="background-color: #f8d7da;">
<td>90</td>
<td>VeChain</td>
<td>VET</td>
<td>$0.08</td>
<td>$0.01</td>
<td><b>-82.65%</b></td>
</tr>
<tr style="background-color: #f8d7da;">
<td>89</td>
<td>POL (ex-MATIC)</td>
<td>POL</td>
<td>$0.70</td>
<td>$0.13</td>
<td><b>-81.84%</b></td>
</tr>
<tr>
<td>88</td>
<td>Worldcoin</td>
<td>WLD</td>
<td>$3.32</td>
<td>$0.63</td>
<td>-80.99%</td>
</tr>
<tr>
<td>87</td>
<td>Official Trump</td>
<td>TRUMP</td>
<td>$28.93</td>
<td>$6.03</td>
<td>-79.15%</td>
</tr>
<tr>
<td>86</td>
<td>Arbitrum</td>
<td>ARB</td>
<td>$1.05</td>
<td>$0.22</td>
<td>-79.08%</td>
</tr>
<tr>
<td>85</td>
<td>Filecoin</td>
<td>FIL</td>
<td>$7.38</td>
<td>$1.58</td>
<td>-78.58%</td>
</tr>
<tr>
<td>84</td>
<td>Pepe</td>
<td>PEPE</td>
<td>$0.000024</td>
<td>$0.000006</td>
<td>-76.73%</td>
</tr>
<tr>
<td>83</td>
<td>Polkadot</td>
<td>DOT</td>
<td>$9.86</td>
<td>$2.31</td>
<td>-76.53%</td>
</tr>
<tr>
<td>82</td>
<td>Toncoin</td>
<td>TON</td>
<td>$6.77</td>
<td>$1.62</td>
<td>-76.13%</td>
</tr>
</table>

### 📊 Monthly Market Summary (2024-2025)

| Month | Avg Price | Total Volume | Avg Daily Return | Trend |
|-------|-----------|--------------|------------------|-------|
| Dec 2024 | $5,359.52 | $8.66T | -0.35% | 📉 |
| Jan 2025 | $5,283.48 | $6.44T | +0.17% | 📈 |
| Feb 2025 | $4,863.87 | $5.12T | -0.77% | 📉 |
| Mar 2025 | $4,149.08 | $4.33T | -0.26% | 📉 |
| Apr 2025 | $4,129.62 | $3.86T | +0.27% | 📈 |
| May 2025 | $4,955.29 | $4.73T | +0.27% | 📈 |
| Jun 2025 | $5,029.17 | $3.50T | +0.01% | ➡️ |
| Jul 2025 | $5,426.06 | $7.34T | +0.58% | 📈 |
| Aug 2025 | $5,465.02 | $7.00T | +0.24% | 📈 |
| Sep 2025 | $5,209.05 | $6.46T | +0.19% | 📈 |
| Oct 2025 | $5,169.21 | $9.44T | -0.28% | 📉 |
| Nov 2025 | $4,341.75 | $7.86T | -0.18% | 📉 |
| Dec 2025 | $4,025.41 | $0.92T | +0.31% | 📈 |

### 🔑 Key Performance Indicators Analyzed

| KPI | Definition | Formula | Use Case |
|-----|------------|---------|----------|
| **Daily Return** | Single-day price change | $(P_t - P_{t-1}) / P_{t-1}$ | Short-term performance |
| **Log Return** | Logarithmic return | $\ln(P_t / P_{t-1})$ | Multi-period aggregation |
| **Volatility** | Return standard deviation | $\sigma = \sqrt{\frac{\sum(r_i - \bar{r})^2}{n-1}}$ | Risk quantification |
| **Sharpe Ratio** | Risk-adjusted return | $(R_p - R_f) / \sigma_p$ | Efficiency comparison |
| **Sortino Ratio** | Downside risk-adjusted | $(R_p - R_f) / \sigma_d$ | Downside focus |
| **Max Drawdown** | Largest peak-to-trough | $\max_t \left(\frac{P_{peak} - P_t}{P_{peak}}\right)$ | Worst-case loss |
| **VaR (95%)** | Value at Risk | 5th percentile of returns | Tail risk measure |
| **CVaR/ES** | Expected Shortfall | Mean of worst 5% returns | Average tail loss |
| **Beta** | Market sensitivity | $\frac{Cov(r_i, r_m)}{Var(r_m)}$ | Systematic risk |
| **Correlation** | Co-movement strength | $\frac{Cov(X,Y)}{\sigma_X \sigma_Y}$ | Diversification |

### 💡 Key Insights Summary

<table>
<tr>
<th width="20%">Finding</th>
<th width="40%">Description</th>
<th width="40%">Investment Implication</th>
</tr>
<tr>
<td>📊 <b>Volatility Clustering</b></td>
<td>High volatility periods tend to cluster together, showing persistence in market stress. Calm periods are followed by calm, volatile by volatile.</td>
<td>Use regime-aware risk models; increase hedges during volatile periods; reduce position sizes when volatility spikes.</td>
</tr>
<tr>
<td>🔗 <b>Correlation Dynamics</b></td>
<td>Correlations between assets increase significantly during market stress events, reducing diversification benefits exactly when they're needed most.</td>
<td>Consider tail hedges; don't rely solely on diversification; use dynamic correlation models for portfolio construction.</td>
</tr>
<tr>
<td>📈 <b>Volume-Return Nexus</b></td>
<td>Abnormally high volume often precedes or accompanies significant price moves. Volume leads price in many cases.</td>
<td>Monitor volume spikes as potential leading indicators; use volume confirmation for trade entries.</td>
</tr>
<tr>
<td>🏛️ <b>Market Cap Tiers</b></td>
<td>Different risk/return profiles exist across large, mid, and small-cap tiers. Large caps more stable, small caps more volatile.</td>
<td>Size-based allocation strategies may add value; tier rotation based on market conditions.</td>
</tr>
<tr>
<td>📅 <b>Calendar Effects</b></td>
<td>Identifiable day-of-week and month-of-year patterns in crypto returns exist, though statistical significance varies.</td>
<td>Tactical timing may improve execution; avoid systematic biases in rebalancing timing.</td>
</tr>
<tr>
<td>🎯 <b>Momentum Persistence</b></td>
<td>Winners tend to continue winning over short horizons (1-4 weeks), but momentum can crash during regime changes.</td>
<td>Momentum strategies may capture continuation patterns; use stop-losses to limit momentum crash exposure.</td>
</tr>
<tr>
<td>⚠️ <b>Fat Tails</b></td>
<td>Return distributions have fat tails—extreme events occur more frequently than normal distribution predicts.</td>
<td>Standard VaR understates risk; use stress testing; consider tail risk measures like CVaR.</td>
</tr>
<tr>
<td>🔄 <b>Regime Switching</b></td>
<td>Markets alternate between distinct regimes (bull, bear, sideways) with different statistical properties in each.</td>
<td>Use regime-aware strategies; adjust parameters based on detected regime; be cautious during transitions.</td>
</tr>
</table>

---

## 🛠️ Technologies & Methodologies

### Technology Stack

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          TECHNOLOGY STACK                               │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌─────────────────┐  ┌─────────────────┐  ┌─────────────────────────┐ │
│  │     Python      │  │     Jupyter     │  │    Data Science         │ │
│  │      3.8+       │──│    Notebook     │──│     Ecosystem           │ │
│  └─────────────────┘  └─────────────────┘  └─────────────────────────┘ │
│           │                    │                       │                │
│           ▼                    ▼                       ▼                │
│  ┌─────────────────────────────────────────────────────────────────────┐│
│  │                       Core Libraries                                ││
│  │  ┌────────────┐  ┌────────────┐  ┌──────────────┐  ┌─────────────┐ ││
│  │  │   Pandas   │  │   NumPy    │  │  Matplotlib  │  │   Seaborn   │ ││
│  │  │ DataFrames │  │   Arrays   │  │    Plots     │  │  Statistics │ ││
│  │  └────────────┘  └────────────┘  └──────────────┘  └─────────────┘ ││
│  └─────────────────────────────────────────────────────────────────────┘│
│           │                    │                       │                │
│           ▼                    ▼                       ▼                │
│  ┌─────────────────────────────────────────────────────────────────────┐│
│  │                     Advanced Analytics                              ││
│  │  ┌────────────┐  ┌────────────────┐  ┌───────────────────────────┐ ││
│  │  │   SciPy    │  │  Scikit-learn  │  │    Statistical Tests      │ ││
│  │  │   Stats    │  │   ML Models    │  │   Hypothesis Testing      │ ││
│  │  └────────────┘  └────────────────┘  └───────────────────────────┘ ││
│  └─────────────────────────────────────────────────────────────────────┘│
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Statistical Methods Applied

| Category | Methods | Implementation |
|----------|---------|----------------|
| **Descriptive Statistics** | Mean, Median, Mode, Std, Skewness, Kurtosis | `pandas`, `scipy.stats` |
| **Distribution Testing** | Jarque-Bera, Shapiro-Wilk, Q-Q plots | `scipy.stats` |
| **Correlation Analysis** | Pearson, Spearman, Rolling correlations | `pandas`, `numpy` |
| **Risk Metrics** | VaR, CVaR, Sharpe, Sortino, Max Drawdown | Custom implementations |
| **Time Series** | Rolling windows, Trend decomposition, Autocorrelation | `pandas` |
| **Clustering** | K-Means, Hierarchical clustering | `sklearn.cluster` |
| **Classification** | Random Forest, Feature importance | `sklearn.ensemble` |
| **Model Evaluation** | ROC-AUC, Precision, Recall, F1, Confusion matrix | `sklearn.metrics` |

### Machine Learning Pipeline

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        ML PIPELINE ARCHITECTURE                         │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────────────────┐ │
│   │  Raw Data    │───▶│   Feature    │───▶│   Train/Test Split       │ │
│   │  33K records │    │  Engineering │    │   80/20 temporal         │ │
│   └──────────────┘    └──────────────┘    └──────────────────────────┘ │
│                                                       │                 │
│                                                       ▼                 │
│   ┌──────────────┐    ┌──────────────┐    ┌──────────────────────────┐ │
│   │  Evaluation  │◀───│    Model     │◀───│   Random Forest          │ │
│   │  Metrics     │    │   Training   │    │   Classifier             │ │
│   └──────────────┘    └──────────────┘    └──────────────────────────┘ │
│          │                                                              │
│          ▼                                                              │
│   ┌─────────────────────────────────────────────────────────────────┐  │
│   │  Output: Classification Report, ROC Curve, Feature Importance   │  │
│   └─────────────────────────────────────────────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### Visualization Types

| Chart Type | Use Case | Library |
|------------|----------|---------|
| 📈 Line plots | Time series trends | `matplotlib` |
| 📊 Histograms | Distribution shape | `matplotlib`, `seaborn` |
| 📦 Box plots | Summary statistics, outliers | `seaborn` |
| 🔥 Heatmaps | Correlation matrices | `seaborn` |
| ⚫ Scatter plots | Bivariate relationships | `matplotlib` |
| 📊 Bar charts | Rankings, comparisons | `matplotlib` |
| 📉 Q-Q plots | Normality assessment | `scipy.stats` |
| 🌊 KDE plots | Density estimation | `seaborn` |
| 🎯 ROC curves | Model performance | `sklearn` |
| 🏔️ Area plots | Cumulative metrics | `matplotlib` |

---

## 👥 Target Audience

This analysis is designed to serve multiple stakeholder groups:

| Audience | Primary Interest | Key Sections | Value Proposition |
|----------|-----------------|--------------|-------------------|
| 🏠 **Retail Investors** | Portfolio allocation, asset selection | 14, 28, 30 | Data-driven investment decisions |
| 🏢 **Institutional Traders** | Quantitative strategies, alpha generation | 17, 18, 27 | Backtested trading signals |
| ⚖️ **Risk Managers** | Exposure monitoring, stress testing | 15, 19, 20, 29 | Comprehensive risk metrics |
| 🎓 **Researchers** | Market microstructure, anomalies | All sections | Academic-quality analysis |
| 📊 **Data Scientists** | ML modeling, feature engineering | 24, 25, 26 | End-to-end ML pipeline |
| 🏛️ **Regulators** | Market surveillance, stability | 11, 16, 22 | Market structure insights |
| 📚 **Students** | Learning data science, finance | All sections | Educational resource |

---

## ⚠️ Disclaimers & Limitations

### Investment Disclaimer

> **⚠️ IMPORTANT:** This analysis is for **educational and research purposes only**. It does not constitute financial advice, investment recommendations, or trading signals. Cryptocurrency investments carry **substantial risk of loss**, including the potential loss of your entire investment. Past performance does not guarantee future results. Always conduct your own research and consult with qualified financial advisors before making investment decisions.

### Analytical Limitations

| Limitation | Description | Mitigation |
|------------|-------------|------------|
| **Historical Data Only** | Analysis uses past data; future may differ significantly | Use as one input among many; combine with fundamental analysis |
| **Survivorship Bias** | Only includes coins that survived to present day | Acknowledge bias; results may overstate returns |
| **Data Quality** | Dependent on source data accuracy from CoinGecko | Basic validation performed; outliers investigated |
| **Model Assumptions** | Statistical models have underlying assumptions that may not hold | Document assumptions; test for violations |
| **Market Evolution** | Crypto markets evolve rapidly; patterns may decay | Regular model updates; out-of-sample testing |
| **Single Period** | Analysis covers only 13 months | Extend analysis when more data available |
| **No Transaction Costs** | Backtests may not include realistic costs | Add transaction cost assumptions |

### Data Caveats

- Prices are daily closing prices (UTC)
- Volume figures are 24-hour aggregates
- Market cap rankings may shift intraday
- Some smaller coins may have data gaps
- Exchange-specific prices may vary

---

## 🤝 Contributing

Contributions are welcome and appreciated! Here's how you can contribute:

### Ways to Contribute

| Type | Description |
|------|-------------|
| 🐛 **Bug Reports** | Open an issue with detailed reproduction steps |
| 💡 **Feature Requests** | Propose new analyses or visualizations |
| 📝 **Documentation** | Fix typos, clarify explanations, add examples |
| 💻 **Code Contributions** | Submit pull requests with enhancements |
| ⭐ **Feedback** | Star the repo and share with others |

### Contribution Process

```bash
# 1. Fork the repository
git fork https://github.com/yourusername/crypto-market-analysis.git

# 2. Create feature branch
git checkout -b feature/YourFeatureName

# 3. Make changes and commit
git add .
git commit -m "Add: Description of your changes"

# 4. Push to your fork
git push origin feature/YourFeatureName

# 5. Open Pull Request
# Go to GitHub and click "New Pull Request"
```

### Code Style Guidelines

- Follow **PEP 8** for Python code
- Use **descriptive variable names**
- Add **comments** for complex logic
- Include **docstrings** for functions
- Maintain **consistent formatting**
- Use **type hints** where appropriate

---

## 📜 License

This project is licensed under the **MIT License** — see below for details:

```
MIT License

Copyright (c) 2025 Arya

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## ✍️ Author

<div align="center">

<table>
<tr>
<td align="center">
<h3>Arya</h3>
<i>Data Analyst & Quantitative Researcher</i>
<br><br>
📊 Cryptocurrency Market Analysis<br>
🐍 Python Data Science<br>
📈 Quantitative Finance<br>
🤖 Machine Learning
</td>
</tr>
</table>

</div>

---

## 🙏 Acknowledgments

Special thanks to the following resources and communities:

| Resource | Contribution |
|----------|--------------|
| **[CoinGecko](https://www.coingecko.com/)** | Comprehensive cryptocurrency data API |
| **[Kaggle](https://www.kaggle.com/)** | Dataset hosting platform |
| **[Python Community](https://www.python.org/)** | Open-source ecosystem |
| **[Pandas Development Team](https://pandas.pydata.org/)** | Data manipulation tools |
| **[Scikit-learn Contributors](https://scikit-learn.org/)** | Machine learning library |
| **[Matplotlib Team](https://matplotlib.org/)** | Visualization foundation |
| **[Seaborn Developers](https://seaborn.pydata.org/)** | Statistical graphics |

---

## 📚 References & Further Reading

### Academic Resources

| Title | Source | Topic |
|-------|--------|-------|
| *Cryptocurrencies: A Survey on the State of the Art* | IEEE Access | Market overview |
| *Bitcoin: A Peer-to-Peer Electronic Cash System* | Satoshi Nakamoto | Foundational |
| *The Cross-Section of Cryptocurrency Returns* | NBER | Factor analysis |
| *Risks and Returns of Cryptocurrency* | Review of Financial Studies | Risk metrics |

### Technical Documentation

- 📘 [Pandas Documentation](https://pandas.pydata.org/docs/)
- 📗 [Scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)
- 📙 [Matplotlib Tutorials](https://matplotlib.org/stable/tutorials/index.html)
- 📕 [Seaborn Tutorial](https://seaborn.pydata.org/tutorial.html)
- 📓 [SciPy Reference](https://docs.scipy.org/doc/scipy/reference/)

### Cryptocurrency Resources

- 🌐 [CoinGecko API Documentation](https://www.coingecko.com/en/api/documentation)
- 📊 [CoinMarketCap](https://coinmarketcap.com/)
- 📈 [Messari Research](https://messari.io/research)
- 🔍 [Glassnode Insights](https://glassnode.com/)
- 📰 [The Block Research](https://www.theblock.co/research)

---

<div align="center">

## 🌟 Support This Project

If you find this project helpful, please consider:

<a href="https://github.com/yourusername/crypto-market-analysis">
  <img src="https://img.shields.io/badge/⭐%20Star-Repository-yellow?style=for-the-badge" alt="Star"/>
</a>
<a href="https://github.com/yourusername/crypto-market-analysis/fork">
  <img src="https://img.shields.io/badge/🍴%20Fork-Repository-blue?style=for-the-badge" alt="Fork"/>
</a>
<a href="https://github.com/yourusername/crypto-market-analysis/issues">
  <img src="https://img.shields.io/badge/🐛%20Report-Issue-red?style=for-the-badge" alt="Issues"/>
</a>

---

### 📬 Contact & Connect

Have questions or suggestions? Feel free to reach out!

---

**Made with ❤️ and Python**

*Analyzing markets, one data point at a time*

---

<sub>Last Updated: December 2025 | Analysis Period: Dec 2024 - Dec 2025</sub>

</div>
