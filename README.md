# Statistical Deep Learning and Time-Series Forecasting

### Summer Research Internship | Indian Institute of Technology Madras (IIT Madras) | 2026

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)](https://www.python.org/)
![Research](https://img.shields.io/badge/Research-Time%20Series%20Forecasting-purple)
![IIT Madras](https://img.shields.io/badge/Institution-IIT%20Madras-maroon)

## Overview

This repository documents my Summer Research Internship at the **Indian Institute of Technology Madras (IIT Madras)**, conducted under the mentorship of **Prof. S. Sundar** during May–July 2026.

The research focused on statistical modelling, hybrid forecasting techniques, periodic autoregressive models, uncertainty quantification and noise-robustness analysis.

The study investigates two benchmark time-series datasets:

- **Wolf Sunspot Number Series (1700–2008):** Historical solar activity observations.
- **Canadian Lynx Population Series (1821–1934):** Historical population data exhibiting cyclic fluctuations.

The primary objective was to implement, analyse and compare classical statistical forecasting models with neural-network-based hybrid approaches and periodic models.

## Research Objectives

1. Analyse the statistical characteristics and temporal patterns of the datasets.
2. Implement classical Box–Jenkins forecasting models.
3. Develop and evaluate neural-network-based hybrid forecasting approaches.
4. Investigate periodic structures using spectral analysis.
5. Construct and compare prediction intervals using Bootstrap and Gaussian Monte Carlo methods.
6. Evaluate forecasting robustness under Gaussian and Student's t-distributed noise.

## Datasets

| Dataset | Time period | Description |
|---|---|---|
| Wolf Sunspot Numbers | 1700–2008 | Annual solar activity observations |
| Canadian Lynx | 1821–1934 | Annual Canadian lynx population observations |

A chronological 80:20 training-testing split was used to preserve temporal ordering and avoid information leakage from future observations.

## Methodology

### 1. Exploratory Time-Series Analysis

- Time-series visualization and trend analysis.
- Autocorrelation Function (ACF).
- Partial Autocorrelation Function (PACF).
- Stationarity testing using the Augmented Dickey-Fuller (ADF) test.
- Spectral analysis for identifying periodic structures.

### 2. Classical Statistical Models

Implemented and investigated the following Box–Jenkins model families:

- Autoregressive (AR)
- Moving Average (MA)
- Autoregressive Moving Average (ARMA)
- Autoregressive Integrated Moving Average (ARIMA)

Model selection involved parameter estimation, grid search and Akaike Information Criterion (AIC)-based comparison.

### 3. Hybrid Forecasting Models

**Zhang Hybrid Model**

An additive hybrid forecasting approach combining ARIMA modelling with a neural network to capture both linear and nonlinear patterns.

**Khashei–Bijari (KB) Hybrid Model**

A dual-component hybrid forecasting approach combining linear time-series modelling and neural-network-based nonlinear modelling.

The hybrid approaches were evaluated against classical statistical models.

### 4. Periodic Autoregressive (PAR) Modelling

- Identification of periodic structures using spectral analysis.
- Estimation of periodic components.
- Construction of Periodic Autoregressive models.
- Investigation of phase-specific autoregressive coefficients.
- Comparison with classical and hybrid forecasting approaches.

### 5. Prediction Interval Construction

Uncertainty quantification was investigated using two approaches:

**Residual Bootstrap**
- Residual resampling.
- Monte Carlo simulation with 1,000 replications.
- Construction of 80% prediction intervals.

**Gaussian Monte Carlo Simulation**
- Gaussian residual assumption.
- Simulation-based prediction intervals.
- Comparison of interval widths and empirical coverage.

### 6. Noise-Robustness Analysis

Forecasting performance was investigated under different noise conditions:

- Zero-mean Gaussian noise.
- Zero-mean Student's t-distributed noise.
- Varying noise intensity levels.
- Comparative evaluation of forecasting performance under noisy observations.

## Repository Structure

```text
iit-madras-time-series-forecasting/
│
├── README.md
│
├── docs/
│   ├── internship-report.pdf
│   ├── presentation.pdf
│   └── presentation.pptx
│
├── notebooks/
│   ├── time-series-analysis.ipynb
│   ├── sunspot-analysis.ipynb
│   └── lynx-analysis.ipynb
│
├── src/
│   ├── classical-models/
│   ├── hybrid-models/
│   ├── periodic-models/
│   └── prediction-intervals/
│
├── results/
│   ├── comparison-tables/
│   └── evaluation/
│
├── figures/
│   ├── sunspots/
│   └── canadian-lynx/
│
├── requirements.txt
└── .gitignore
```

*The structure above is the intended organization. Individual files and folders will be added as the source code is separated and verified.*

## Technologies and Tools

- Python
- NumPy
- Pandas
- SciPy
- Statsmodels
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## Research Deliverables

This repository is intended to contain:

- Research implementation and source code.
- Jupyter notebooks documenting the experiments.
- Internship report.
- Final presentation slides.
- Forecast visualizations.
- Model comparison and evaluation tables.
- Prediction interval and noise-robustness analysis.

## Key Learning Outcomes

Through this research internship, I gained practical experience in:

- Statistical time-series modelling and forecasting.
- Classical and hybrid predictive modelling.
- Neural-network-based nonlinear forecasting.
- Model selection and parameter estimation.
- Periodicity and spectral analysis.
- Uncertainty quantification.
- Monte Carlo simulation and Bootstrap methods.
- Robustness evaluation under noisy observations.
- Scientific computing and research documentation.

## Documentation

- [Internship Report](docs/internship-report.pdf)
- [Final Presentation (PDF)](docs/presentation.pdf)
- [Final Presentation (PPTX)](docs/presentation.pptx)

*These links will become active once the corresponding files are uploaded.*

## Acknowledgement

I sincerely thank **Prof. S. Sundar** and the Indian Institute of Technology Madras for the opportunity to undertake this summer research internship and explore statistical deep learning and time-series forecasting.

## Author

**Mahak Singh**

B.Tech – Computer Science and Engineering  
National Institute of Technology Mizoram

- GitHub: [MAHAKSINGH1295](https://github.com/MAHAKSINGH1295)
- LinkedIn: [Mahak Singh](https://www.linkedin.com/in/mahak-singh-1295/)

---

*This repository is maintained for academic, research and educational purposes. Please refer to the original research publications and dataset sources when reusing the methodologies or data.*
