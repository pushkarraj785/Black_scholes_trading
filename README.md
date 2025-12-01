# Black-Scholes Option Pricing & Statistical Arbitrage Strategy

This project implements the Black-Scholes-Merton (BSM) option pricing model in Python to evaluate call options on the Nifty 50 index. It utilizes real-time market data to calculate realized volatility and theoretical fair values, followed by a Monte Carlo simulation (100,000 runs) to statistically determine the expected Profit/Loss (P/L) and equity curve of the trading strategy.

📈 ## Project Overview

The core objective is to identify statistical edges in option pricing by comparing theoretical Black-Scholes prices against simulated market movements.

### Key Features:

*   **Automated Data Fetching**: Retrives 1-year historical data for the Nifty 50 (^NSEI) using yfinance.
*   **Volatility Modeling**: Calculates annualized realized volatility and rolling 30-day volatility.
*   **Black-Scholes Implementation**: Custom Python implementation of the BSM call option formula using scipy.stats.
*   **Monte Carlo Simulation**: Uses Geometric Brownian Motion (GBM) to generate 100,000 distinct price paths to expiry.
*   **Performance Analytics**: Visualizes P/L distributions, win/loss ratios, and cumulative equity curves.

🛠️ ## Installation & Requirements

Ensure you have Python 3.8+ installed. You can install the required dependencies using pip:

```Bash
pip install numpy pandas matplotlib scipy yfinance qfin
```

**Dependencies:**

*   **numpy & pandas**: Data manipulation and numerical operations.
*   **matplotlib**: Visualization of price trends and simulation results.
*   **scipy**: Normal distribution functions for BSM formulas.
*   **yfinance**: Fetching market data.
*   **qfin**: Quantitative finance library used for geometric brownian motion simulations.

🧮 ## Mathematical Logic

### The Black-Scholes Model

The notebook uses the standard BSM formula for European Call Options:

$$C = S_t \Phi(d_1) - K e^{-rt} \Phi(d_2)$$

Where:

*   $S_t$: Current stock price.
*   $K$: Strike price.
*   $r$: Risk-free interest rate (set to ~6.5% for Indian markets).
*   $\sigma$: Annualized volatility.
*   $t$: Time to expiry (in years).

### Monte Carlo Simulation

To test the "edge," the strategy simulates asset paths using:

$$dS_t = \mu S_t dt + \sigma S_t dW_t$$

It calculates the payoff max(S_T - K, 0) for 100,000 iterations and compares it against the premium paid.

🚀 ## Usage Guide

**Clone the Repository:**

```Bash
git clone https://github.com/yourusername/black-scholes-trading.git
```

**Open the Notebook:**

Launch Jupyter Lab or Jupyter Notebook and open `Black-ScholesTrading.ipynb`.

**Configure Expiry:**

Locate the "Option parameters" cell and update the `expiry_date` to a future date:

```Python
expiry_date = date(2025, 11, 25) # Format: YYYY, MM, DD
```

**Run All Cells:**

Execute the notebook to fetch data, calculate prices, and generate simulation graphs.

📊 ## Visualizations

The notebook generates the following analytical plots:

*   **Market Analysis**: Historical Price vs. Rolling 30-Day Volatility.
*   **P/L Distribution**: A histogram showing the frequency of profitable vs. losing trades across 100k simulations.
*   **Cumulative Equity Curve**: Displays the theoretical growth of a portfolio executing this strategy over time.
*   **Win/Loss Bar Chart**: Visualizes the statistical win rate of the strategy.

⚠️ ## Limitations

*   **Assumption of Log-Normality**: The model assumes asset prices follow GBM, which does not account for market jumps ("fat tails").
*   **Constant Volatility**: Black-Scholes assumes constant volatility to expiry, whereas real markets exhibit volatility smiles/skews.
*   **Transaction Costs**: The current simulation does not factor in brokerage fees, slippage, or bid-ask spreads.

📝 ## Disclaimer

This software is for educational and research purposes only. Do not use this code for live financial trading without thorough backtesting and risk management. Option trading involves significant risk and is not suitable for every investor.

**License**: MIT