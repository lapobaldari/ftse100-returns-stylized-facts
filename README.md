# Empirical Analysis of FTSE 100 Returns: Stylized Facts and Factor Models

An empirical study of the statistical properties of FTSE 100 daily, weekly, monthly and annual log returns (1986-2024), testing seven stylized facts of financial returns and estimating CAPM and Fama-French three-factor models.

Developed as the midterm project for the Financial Econometrics with Python course at EDHEC Business School.

## Quick Start

```bash
pip install -r requirements.txt
jupyter notebook FinancialEconometrics.ipynb
```

Run cells sequentially. The notebook fetches FTSE 100 data via Yahoo Finance and loads Fama-French factors from the included CSV.

## Project Structure

```
ftse100-empirical-finance/
    FinancialEconometrics.ipynb       # Full analysis (code + output + plots)
    Econometrics_Midterm.pdf          # Written report with commentary
    FF_Research_Data_Factors_Monthly.csv   # Fama-French 3 factors + RF (monthly)
    requirements.txt
    README.md
```

## Data

**FTSE 100 Index**: daily adjusted closing prices from Yahoo Finance, 1 January 1986 to 31 December 2024. Log returns are computed at daily, weekly, monthly and annual frequency.

**Fama-French Factors**: monthly Mkt-RF, SMB, HML and RF downloaded from Kenneth French's Data Library. Used for the CAPM and three-factor regressions in Question 2.

## Analysis Overview

### Question 1: Stylized Facts of Financial Returns

The analysis tests whether FTSE 100 log returns conform to seven well-documented empirical regularities:

**Stylized Fact 2 - Stationarity**: log returns are weakly stationary. Visual inspection of daily and monthly return distributions shows stable mean and variance over the full sample. The Augmented Dickey-Fuller test rejects the unit root for returns (while failing to reject for prices), confirming stationarity.

**Stylized Fact 3 - Negative Skewness**: the return distribution is asymmetric, with skewness between -0.57 (daily) and -0.84 (annual). Rolling 252-day skewness frequently falls below the 95% confidence band, indicating persistent negative asymmetry. This reflects the tendency for market crashes to be sharper than rallies.

**Stylized Fact 4 - Excess Kurtosis (Fat Tails)**: returns are leptokurtic, with excess kurtosis of 10.41 at daily frequency. QQ plots show systematic deviations from the normal distribution in both tails. Rolling kurtosis is consistently above the Gaussian benchmark. Extreme price movements occur far more frequently than a normal distribution would predict.

**Stylized Fact 5 - Aggregational Gaussianity**: as the return horizon increases (daily to weekly to monthly to annual), the distribution converges towards normality. Kurtosis drops from 13.41 (daily) to 3.60 (annual), approaching the Gaussian benchmark of 3. The Jarque-Bera test rejects normality at all frequencies except annual (p-value = 7.6%), and the Lilliefors test p-value rises from 0% (daily) to 44% (annual).

**Stylized Fact 6 - Absence of Autocorrelation in Returns**: the ACF of log returns shows no significant serial dependence at monthly frequency (all coefficients within Bartlett bands, high Box-Pierce and Ljung-Box p-values). Some weak autocorrelation appears in daily returns at short lags, but this is consistent with microstructure effects and disappears at lower frequencies.

**Stylized Fact 7 - Volatility Clustering**: squared and absolute returns exhibit significant positive autocorrelation that persists over long lags, confirmed by Ljung-Box tests with p-values of zero across all frequencies. The 252-day rolling standard deviation shows alternating regimes of high and low volatility, with prominent spikes during the 2008 financial crisis and the 2020 pandemic.

**Stylized Fact 8 - Leverage Effect**: cross-correlations between lagged returns and squared returns are predominantly negative during the first eight lags, consistent with the empirical observation that price declines tend to increase subsequent volatility. The effect is visible in sign but mild in magnitude, typical of broad equity indices.

### Question 2: CAPM and Fama-French Three-Factor Model

Monthly excess returns of the FTSE 100 are regressed on two factor models over the full sample (1986-2024):

**CAPM**: R_FTSE - Rf = alpha + beta_MKT * (R_MKT - Rf) + epsilon

The estimated market beta (0.088) is highly significant, indicating the FTSE 100 moves with the broad market but with below-unity sensitivity (defensive index). Jensen's alpha is -0.27 and statistically significant, suggesting the FTSE 100 underperforms on a risk-adjusted basis relative to the global market portfolio. R-squared = 0.51.

**Fama-French 3-Factor**: R_FTSE - Rf = alpha + beta_MKT * (R_MKT - Rf) + beta_SMB * SMB + beta_HML * HML + epsilon

Market beta (0.091) remains significant. SMB (-0.004) is not significant, expected for a large-cap benchmark. HML (0.016) is significant and positive, reflecting the FTSE 100's tilt towards value sectors (banks, energy, utilities). Adjusted R-squared improves marginally to 0.52. Alpha remains negative and significant (-0.28), indicating that additional risk factors beyond MKT, SMB and HML are needed to fully explain FTSE 100 returns.

## Methods

- Log returns computed from adjusted closing prices
- Descriptive statistics (mean, std, skewness, kurtosis, quantiles) at four frequencies
- Jarque-Bera, Lilliefors, Kolmogorov-Smirnov normality tests
- ACF with Bartlett confidence bands
- Box-Pierce and Ljung-Box autocorrelation tests (lags 1-25)
- Rolling moments (252-day window) for skewness, kurtosis, standard deviation
- QQ plots against the normal distribution at all frequencies
- Cross-correlation function for leverage effect analysis
- OLS regression with Newey-West standard errors for factor models

## Requirements

- Python 3.9+
- pandas, numpy, matplotlib, seaborn, scipy, statsmodels, yfinance

## References

- Cont, R. (2001). Empirical Properties of Asset Returns: Stylized Facts and Statistical Issues. *Quantitative Finance*.
- Fama, E. and French, K. (1993). Common Risk Factors in the Returns on Stocks and Bonds. *Journal of Financial Economics*.
- Kenneth R. French Data Library: https://mba.tuck.dartmouth.edu/pages/faculty/ken.french/data_library.html
