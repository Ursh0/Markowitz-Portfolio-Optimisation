# Portfolio Optimisation Lab (Markowitz + Single Index Model)

A spreadsheet-based portfolio analytics project that builds and compares
optimal portfolios using **Modern Portfolio Theory (Markowitz
mean--variance)** and the **Single Index Model (SIM)**.

Private repository - contact me for access

## Universe & data

-   10 US large-cap equities: **ADBE, MCD, BLK, GOOGL, AMZN, MA, IBM,
    JPM, WMT, CVX**
-   Market proxy: **S&P 500**
-   Monthly total returns (incl. dividends), **Jan 2014 -- Dec 2018**
-   Risk-free rate assumed constant at **3% p.a.** (0.25% monthly)

## Markowitz (Mean--Variance)

-   Compute annualised **expected returns**, **volatility**, and
    **covariance matrix**
-   Construct the **Minimum Variance Frontier** and **Efficient
    Frontier**
-   Solve for:
    -   **Global Minimum Variance Portfolio (GMVP)**
    -   **Optimal Risky Portfolio (tangency portfolio, max Sharpe)**
    -   **Capital Allocation Line (CAL)**
    -   **Optimal complete portfolio** for a given risk aversion
        (utility maximisation)
-   Run both:
    -   **Unconstrained** (long/short)
    -   **Constrained** (long-only)

## Single Index Model (SIM)

-   Compute monthly **excess returns** for each stock and the market
-   Estimate **α** and **β** via regression: (R_i = α_i + β_i R_M + ε_i)
-   Decompose variance into **systematic** and **idiosyncratic**
    components
-   Build the SIM **variance--covariance matrix** using:
    -   diag: (σ_i\^2)
    -   off-diag: (β_i β_j σ_M\^2) (assumes zero residual correlation)
-   Solve SIM-based:
    -   **GMVP**
    -   **Optimal Risky Portfolio**
-   Run both long/short and long-only variants

## Key outputs

-   Efficient frontiers (Markowitz vs SIM)
-   GMVP and tangency portfolios under each model
-   Impact analysis of **short-selling constraints**
-   Model comparison discussion (why Markowitz and SIM differ in
    practice)

## Tools

-   Excel (Solver for optimisation)
-   Regression + matrix calculations (variance/covariance, portfolio
    metrics)
