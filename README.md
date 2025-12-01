# 🧊 Volatility Arbitrage Hunter & 3D Surface Analyzer

A sophisticated quantitative finance tool designed to identify statistical arbitrage opportunities in the options market. By combining the Black-Scholes-Merton model with 3D Implied Volatility (IV) Surface visualization, this project scans option chains in real-time to find contracts that are mathematically mispriced relative to the market consensus.

## 📖 Table of Contents

- [Project Overview](#project-overview)
- [Key Features](#key-features)
- [Mathematical Framework](#mathematical-framework)
- [Installation & Requirements](#installation--requirements)
- [Usage Guide](#usage-guide)
- [Interpreting the 3D Surface](#interpreting-the-3d-surface)
- [Project Structure](#project-structure)
- [Disclaimer](#disclaimer)

---

## 🔭 Project Overview

In efficient markets, option prices are driven by the underlying price, time to expiry, and Implied Volatility (IV). However, markets often exhibit a "Volatility Smile" or "Skew," where IV differs across strike prices and expirations.

This tool:

- Scrapes live option chains for any US ticker (e.g., NVDA, SPY).
- Reverse-Engineers the specific Implied Volatility for every single option contract.
- Constructs a 3D Volatility Surface ($x=$ Strike, $y=$ Time, $z=$ IV).
- Detects anomalies where an individual option's IV deviates significantly from the surface mean (Arbitrage candidates).

---

## 🌟 Key Features

- **Black-Scholes Engine**: A custom Python class that calculates theoretical prices and all major Greeks (Delta $\Delta$, Gamma $\Gamma$, Vega $\nu$, Theta $\Theta$).
- **Dynamic Risk-Free Rate**: Automatically fetches the live 10-Year Treasury Yield (^TNX) to use as the risk-free rate ($r$).
- **IV Solver**: Uses the Brentq root-finding algorithm to solve for Implied Volatility with high precision.
- **Arbitrage Scanner**: Classifies options as Undervalued, Overvalued, or Fair based on a statistical deviation threshold ($\pm 15\%$ from the median IV).
- **Interactive 3D Visualization**: A Plotly-based 3D graph allowing you to rotate and zoom into the volatility surface to visually spot market inefficiencies.

---

## 🧮 Mathematical Framework

### 1. The Black-Scholes Pricing Formula

The core engine calculates the fair value of call options using:

$$C(S, t) = S_t N(d_1) - K e^{-rT} N(d_2)$$

Where:

$$d_1 = \frac{\ln(S_t/K) + (r + \sigma^2/2)T}{\sigma\sqrt{T}}$$

$$d_2 = d_1 - \sigma\sqrt{T}$$

### 2. Implied Volatility (IV)

Since $\sigma$ (volatility) cannot be isolated algebraically, we solve for it numerically by minimizing the difference between the Market Price and the Black-Scholes Price:

$$\text{Find } \sigma \text{ such that: } | C_{market} - C_{BS}(\sigma) | \approx 0$$

### 3. Valuation Logic

We establish a "Fair IV" baseline using the median IV for a specific expiration date.

- **Undervalued (Buy Signal)**: $IV_{option} < 0.85 \times \text{Median}(IV)$
- **Overvalued (Sell Signal)**: $IV_{option} > 1.15 \times \text{Median}(IV)$

---

## ⚙️ Installation & Requirements

Ensure you have Python 3.8+ installed.

### 1. Clone the Repository

```bash
git clone https://github.com/yourusername/volatility-arbitrage-hunter.git
cd volatility-arbitrage-hunter
```

### 2. Install Dependencies

Install the required libraries using pip:

```bash
pip install pandas numpy yfinance scipy plotly
```

**Libraries Used:**

- **yfinance**: Real-time market data API.
- **scipy.stats**: Normal distribution functions.
- **scipy.optimize**: Brent's method for root finding (IV calculation).
- **plotly**: Interactive 3D graphing.
- **pandas / numpy**: Data manipulation.

---

## 🚀 Usage Guide

**Open the Notebook:**

Launch `DA.ipynb` in Jupyter Lab or Notebook.

**Configure the Ticker:**

Scroll to Step 3 and find the configuration block:

```python
# === CONFIGURATION ===
TICKER = "NVDA"  # Change this to SPY, TSLA, AAPL, etc.
# =====================
```

**Run the Analysis:**

Execute all cells. The script will:
- Fetch hundreds/thousands of option contracts.
- Calculate Greeks and IV for each.
- Filter out illiquid contracts (Volume = 0).

**View Results:**

- A dataframe of "Opportunities" will be printed.
- An interactive 3D plot will appear at the bottom.
- A CSV file named `[Ticker]_Options_Data.csv` will be saved locally.

---

## 📊 Interpreting the 3D Surface

The 3D visualization is the highlight of this tool. Here is how to read it:

**Axes:**
- **X-Axis (Strike Price)**: The price at which the option can be exercised.
- **Y-Axis (Time to Maturity)**: Years remaining until expiration.
- **Z-Axis (Implied Volatility)**: The height of the surface represents how "expensive" the options are.

**Color Legend:**

- **The Mesh (Surface)**: This represents the Market Consensus. A "Smile" shape is normal (OTM options usually have higher IV).
- **🟢 Green Spheres (Undervalued)**: These points sit below the surface. Strategy: These options are statistically cheap. Buying them offers cheaper exposure to Gamma/Delta.
- **♦️ Red Diamonds (Overvalued)**: These points sit above the surface. Strategy: These options are statistically expensive. Writing (selling) these contracts allows you to capture inflated premiums.

---

## 📂 Project Structure

```
├── DA.ipynb                   # Main analysis notebook
├── NVDA_Options_Data.csv      # Output data (generated after running)
├── README.md                  # Project documentation
└── requirements.txt           # List of dependencies
```

**Key Functions in DA.ipynb:**

- `BlackScholesModel`: Class encapsulating pricing logic and Greek calculations.
- `get_risk_free_rate()`: Dynamically fetches the 10-year treasury yield.
- `get_full_option_chain()`: Scrapes and cleans option data.
- `implied_volatility()`: The numerical solver for IV.

---

## ⚠️ Disclaimer

This software is for **educational and research purposes only**.

- Quantitative models rely on assumptions (e.g., Log-Normality) that do not always hold true in real markets.
- "Undervalued" options may be cheap for a reason (e.g., pending news, earnings, or liquidity risk).
- Always perform due diligence before making financial decisions.

**Author**: Pushkar Raj  
**License**: MIT