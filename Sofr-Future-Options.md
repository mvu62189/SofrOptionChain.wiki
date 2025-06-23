# **SofrOptionChain Project Wiki**

This wiki provides a overview of the SofrOptionChain application, designed for finance professionals. It outlines the system's architecture, its core analytical capabilities, the underlying quantitative methodologies, and our roadmap for future enhancements.

## **1\. Project Overview**

The SofrOptionChain application is an automated, end-to-end system for acquiring, processing, and analyzing SOFR (Secured Overnight Financing Rate) futures option market data. Its objective is to calibrate the industry-standard SABR (Stochastic Alpha Beta Rho) model to market-implied volatilities. The system is engineered to navigate the 100-rate quoting convention of SOFR futures, providing calibration routines that yield the SABR parameters (α,β,ρ,ν). These parameters are inputs for derivatives pricing, risk management (e.g., Greeks computation), and the analysis of the SOFR volatility surface.

**Key Value Proposition:**

* **Automated Data Pipeline:** Reduces effort in data acquisition and preparation from Bloomberg.  
* **Specialized SOFR Handling:** Interprets SOFR's 100-rate quoting for option moneyness and model inputs.  
* **SABR Calibration:** Provides production-grade calibration routines to derive actionable volatility parameters.  
* **Foundation for Derivatives Analytics:** Serves as the bedrock for analytics, pricing, and risk management of SOFR future options.

## **2\. Getting Started**

For experienced quantitative analysts or developers, setting up SofrOptionChain locally is straightforward. For someone who is starting out, here is how:

1. **Clone the Repository:**  
   git clone https://github.com/your-username/SofrOptionChain.git  
   cd SofrOptionChain

2. **Create a Virtual Environment:**  
   python \-m venv venv  
   source venv/bin/activate  \# On Windows: \`venv\\Scripts\\activate\`

3. **Install Dependencies:**  
   pip install \-r requirements.txt

4. **Configure API Access:**  
   * Populate config/api\_config.json with your Bloomberg API credentials or connection details.  
5. Execute the Pipeline:  
   The core analytical pipeline can be initiated via src/main.py. Consult its internal documentation for specific command-line arguments to control calibration modes and data processing.  
   python src/main.py

## **3\. Project Structure**

The finished project structure will look like:

SofrOptionChain/  
├── data/--------------------\# Storage for ingested data and processed analytical datasets.  
│----├── raw/-------------------\# (Optional) Direct Bloomberg API dumps for review.  
│----└── processed/------------\# Cleaned option chain data in Parquet format, ready for analysis.  
├── src/----------------------\# Primary code for the application's logic.  
│----├── data\_ingestion/-------\# Modules for Bloomberg API integration and data retrieval.  
│----├── data\_processing/------\# Modules for data cleaning, liquidity filtering, and handling  
│----│-------------------------\# SOFR-specific quoting conventions (e.g., strike inversion).  
│----├── models/----------------\# Implementations of financial option pricing and volatility models  
│----│-------------------------\# (e.g., Bachelier for implied volatility, SABR for surface modeling).  
│----├── calibration/----------\# Algorithms for fitting the SABR model to market data, including  
│----│-------------------------\# objective functions and optimization routines.  
│----├── utils/---------------\# Purpose utility functions (e.g., configuration management, logging).  
│----└── main.py--------------\# Orchestrates the data processing and calibration pipeline.  
├── config/------------------\# System configuration, including API keys, calibration bounds, and logging settings.  
├── notebooks/---------------\# Jupyter notebooks for interactive data exploration, ad-hoc analysis,  
│----------------------------\# model testing, and visualization of calibration results.  
├── tests/-------------------\# Unit and integration tests to ensure code correctness and  
│----------------------------\# model integrity.  
├── .gitignore----------------\# Standard Git ignore file.  
├── README.md------------------\# Project's README file.  
└── requirements.txt-----------\# Lists all Python package dependencies.

## **4\. The SofrOptionChain Analytical Pipeline**

The system operates through a structured multi-stage analytical pipeline, transforming market quotes into calibrated volatility surface parameters:

### **4.1. Data Ingestion & Refinement**

1. **SOFR Futures Discovery:** The pipeline initiates by identifying active SOFR futures contracts that possess corresponding option chains on Bloomberg.  
2. **Option Chain Retrieval:** Full option chain data, including strikes, expiries, bid/ask quotes, volume, and open interest, is programmatically pulled from the Bloomberg API.  
3. **Initial Data Quality Filtering:** Raw data undergoes a cleaning phase to remove outliers, apply bid/ask spread filters, and manage missing data points.  
4. **Persistent Storage:** Cleaned option chain data is stored in Parquet format for efficient, columnar access, optimizing subsequent analytical steps.

### **4.2. Pre-Calibration Preparation**

1. **Data Hydration:** Relevant Parquet datasets are loaded into memory, forming the basis for implied volatility calculations.  
2. **Liquidity Domain Definition:** Options are filtered to focus on the "liquid region" of the option chain. This step prunes illiquid or noisy contracts, focusing the calibration on options with meaningful market activity (e.g., sufficient volume, open interest, and tight bid/ask spreads relative to moneyness).   
3. **Mid-Price Computation:** Option mid-prices ((Bid \+ Ask) / 2) are calculated as the market inputs for implied volatility derivation.  
4. **Implied Volatility Derivation (Bachelier Model):** Implied volatilities are primarily derived using the **Bachelier (Normal) Model** and **Black76 (LogNormal) Model**. Bachelier model is chosen over Black76 to address negative interest rate possibility, and the normal distribution assumption for the underlying rate is appropriate for fixed income derivatives. The pipeline by default inverts the Bachelier pricing formula to extract implied normal volatilities.

### **4.3. SABR Model Calibration**

The prepared data, enriched with implied volatilities, is then used for SABR model calibration.

1. **The SABR Model:** The SABR model (Hagan et al., 2002\) is a stochastic volatility model known for effectively capturing the observed smile and skew in implied volatility surfaces. It models the forward rate and its volatility stochastically, characterized by:  
   * α: At-the-money volatility level.  
   * β: Elasticity of volatility to the forward rate (often fixed at 0 for normal SABR in rate markets).  
   * ρ: Correlation between the forward rate and its volatility.  
   * ν: Volatility-of-volatility (vol-of-vol).  
     The SABR approximation provides a function σSABR​(K,F,T,α,β,ρ,ν) for implied volatility.  
2. **Calibration Objective:** The calibration objective is to minimize the **Vega-weighted Sum of Squared Errors (SSE)** between market-implied volatilities (σimplied,i​) and those predicted by the SABR model (σSABR​):Minimize i=1∑N​Vegai2​(σimplied,i​−σSABR​(Ki​,F,T,α,β,ρ,ν))2  
   This weighting scheme prioritizes options with the highest Vega (typically ATM options), ensuring the model accurately fits the liquid and actively traded parts of the volatility surface.  
3. **Calibration Methodologies:** The application offers a suite of calibration functions, balancing accuracy and computational efficiency:  
   * Pre-Calibrate **Beta:** For SOFR, β=0 (Normal SABR) or other fixed value is common. If not fixed, run a historical regression for β over a long period to get a stable estimate, then fix it during daily calibration.

   * full **calibration:** A two-step approach leveraging **Differential Evolution** for global exploration to find a initial guess, followed by **L-BFGS-B** for local convergence. Ideal for initial or comprehensive calibrations.  
   * fast **calibration:** Employs **L-BFGS-B** with pre-calibrated parameters loaded from a configuration file, enabling high-speed recalibration for real-time applications.  

   * **OR**

   * Staged Optimization: Implement a robust multi-stage process. For example:
      * Stage 1: Calibrate ρ and ν (the smile shape drivers) with α fixed to a reasonable ATM historical average.
      * Stage 2: Calibrate α (the level driver) with ρ,ν from Stage 1.
      * Stage 3: Use these as a strong initial guess for a final L-BFGS-B refinement of all active parameters. This significantly improves stability.

4. **Addition:**
   * **Add penalty terms to objective function, penalize:**
      * Extreme parameter values (e.g., ρ too close to ±1, ν too high/low).
      * Large day-to-day jumps in parameters (if you're tracking history).
      * Deviations from a smooth implied volatility surface.

   * **Parameter Sensitivity:** customize weights when to a region when calibrating certain parameters.
      * e.g. when refining ρ and ν, give more weight to OTM options (where skew/smile is more pronounced)
      * Quantify Parameter Uncertainty: Implement bootstrap resampling (src/calibration/validation.py). Recalibrate many times on resampled data subsets. The distribution of parameters will give a confidence intervals. If these intervals are wide, the calibrated parameters are unstable.
      * Comprehensive Error Metrics: Beyond simple SSE, calculate Root Mean Squared Relative Error (RMSRE) on IVs and, more importantly, Root Mean Squared Error on Option Prices (RMSE Price).
      * Out-of-Sample Performance: Implement a framework to calibrate on one day's data and test the fit on options not used in calibration or on future market data.
      * Structured Logging & Alerts: If calibration fails, or if arbitrage conditions are violated, or if errors are too high, the system should alert, not just log.
   
   * **Arbitrage-Free fits**
      * Automated **Static Arbitrage Checks** (src/calibration/validation.py - new module):
         * **Convexity in Strike (Butterfly Spreads):** Explicitly check that all butterfly spreads (derived from calibrated IVs) are non-negative. This is mathematically equivalent to the implied probability density function being non-negative.
         * **Monotonicity in Strike:* Check that call prices (derived from calibrated IVs) are non-increasing with strike.
         * **Monotonicity in Time to Maturity (Calendar Spreads):* Ensure that call prices (or implied total variance) are non-decreasing with time to maturity.
      * Flagging & Alerts:* The system MUST flag these violations prominently in diagnose_sabr.py and log them in sabr_run.py. If arbitrage exists, the calibration failed.

   * 

## **5\. Workflow & Applications**

The typical workflow and application areas include:

1. **Automated Data Ingestion:** Daily or intra-day automated retrieval of SOFR option chain data.  
2. **Volatility Surface Construction:** Generating implied volatility surfaces from market data, with correct handling of SOFR conventions.  
3. **Model Calibration:** Obtaining consistently calibrated SABR parameters that accurately reflect the observed market volatility smile and skew for various maturities.  
4. **Pricing & Risk Management:** Utilizing the calibrated SABR parameters for:  
   * Pricing new or illiquid SOFR options.  
   * Calculating first- and second-order Greeks (Delta, Gamma, Vega, Theta, Rho, Vanna, Volga) for hedging and risk exposure analysis.  
   * Performing scenario analysis to understand portfolio sensitivities to changes in rates and volatilities.  
5. **Historical Analysis:** Tracking the evolution of SABR parameters over time to understand market regimes, model stability, and inform parameter priors.  
6. **Model Validation:** Systematically evaluating the model's fit and out-of-sample performance against market data.

## **6\. Roadmap Past, Ongoing and Future**

The SofrOptionChain project is positioned for evolution, with several key initiatives planned:

### **Operational & Data Foundation**

* **Automated Data Acquisition Scheduling:** Implementing scheduling for periodic, lights-out data collection and processing.  
* **Enhanced Error Reporting and Logging:** Further improving logging granularity and error handling for production environments.  
* **Refined Data Inclusion Strategy:** Developing liquidity filters to conditionally incorporate zero-volume options with tight bid/ask spreads, including checks for quote freshness, and exploring dynamic, granular weighting schemes based on liquidity profiles.

### **Analytics & User Interaction**

* **Dashboard & Visualization:** Building an interactive web-based dashboard for visualizing option chains, implied volatility surfaces (2D/3D), overlaid calibrated SABR surfaces, and residual plots for calibration quality assessment.  
* **Greeks & Scenario Tools:** Expanding the suite of callable functions to include all relevant SABR Greeks and developing a framework for scenario testing and P\&L attribution.

### **Model Expansion & Research**

* **Historical Calibration Database:** Integrating with a database (e.g., Firestore for scalability and real-time updates) to store historical calibrated parameters, implied volatility surfaces, and relevant market data, enabling time series analysis.  
* **Calibration Techniques:** Investigating and implementing alternative calibration metrics (e.g., moneyness-weighted SSE, total variance weighting) and exploring methodologies such as **Bayesian Calibration** for parameter estimation and uncertainty quantification.  
* **Model Validation & Stress Testing Framework:** Developing a framework for systematic out-of-sample validation, stress testing under market conditions, and sensitivity analysis of parameters.  
* **Greeks Calculation:** Implementations of SABR Greeks (Delta, Gamma, Vega, etc.) for hedging
* **Beta Calibration:** Implementing the capability to calibrate the β parameter dynamically, carefully managing potential instability, to allow for model flexibility in capturing smile dynamics.  
* **Integration of Alternative Models:** Evaluating and integrating other relevant interest rate models, such as **Heath-Jarrow-Morton (HJM) framework**, to provide multi-curve pricing capabilities and a view of the yield curve and its derivatives.

### **Production & User Control**

* **User Configuration Interface:** Developing a user-friendly interface for analysts to easily configure calibration settings, parameter bounds, and data filtering thresholds without direct code modification.

This roadmap aims to evolve SofrOptionChain into an automated analytical platform for SOFR derivatives, supporting pricing, risk management, and market insights.

Below is an initial preview of the workspace

![image](https://github.com/user-attachments/assets/701684bb-a074-4d9f-b561-117f365b3c43)
