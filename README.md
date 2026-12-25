# Neural Martingale Monte Carlo Estimators for Pricing Data Generation

**Variance reduction for exotic option pricing and synthetic training datasets**

[**Public Home Page**](https://elmehdimhaidi.github.io/Neural-Martingale-Monte-Carlo-Estimators-for-Pricing-Data-Generation/)

[**Research Paper**](https://elmehdimhaidi.github.io/Neural-Martingale-Monte-Carlo-Estimators-for-Pricing-Data-Generation/research-paper.html) · [**Interactive Pricing Data Lab**](https://elmehdimhaidi.github.io/Neural-Martingale-Monte-Carlo-Estimators-for-Pricing-Data-Generation/pricing-data-lab.html)

## Research objective

Generate statistically precise synthetic option valuations at a lower computational cost to support the training of exotic-pricing surrogates. The study considers three-asset worst-of down-and-out calls on the S&P 500, Nasdaq-100 and Russell 2000, with particular attention to the region close to the knock-out barrier.

## Data Sources and Characteristics

Market data were extracted from Bloomberg on 16 November 2026 and cover three US equity indices: S&P 500 (SPX), Nasdaq-100 (NDX) and Russell 2000 (RUT).

- **Historical prices:** ten years of daily observations, from November 2016 to November 2026 (2,513 observations per index).
- **Options data:** 1,943 option observations across multiple strikes and six maturities (1M, 3M, 6M, 9M, 1Y and 2Y).
- **Volatility indices:** VIX, VXN and RVX.
- **Interest rates:** USD SOFR data.

The dataset supports volatility surface construction, volatility models calibration, correlation regime estimation, historical drift estimation and risk-neutral pricing.

## Methodology

- **Baselines:** standard Monte Carlo and antithetic variates.
- **Neural martingale estimator:** a shared feedforward network, a barrier-specific specialist trained with an Itô-energy loss, and independent pilot calibration of the control amplitude.
- **Evaluation:** paired variance-ratio inference, correlation scenarios, sensitivity to barrier distance and market states, and end-to-end computational efficiency including pilot calibration.
- **Implementation:** simulation and neural-inference optimization, with CPU-time comparisons at matched trajectory budgets.

## Key findings

| Research benchmark | Result |
| --- | ---: |
| Variance reduction vs. standard MC, 40 pp from barrier, 6,000 paths | 96.9% |
| Variance ratio, MC / neural estimator, same state | 32.14× (95% CI: 29.59–34.65) |
| Variance ratio, antithetic / neural estimator, same state | 95% CI: 7.25–8.56 |
| Statistical efficiency per unit CPU time vs. standard MC, 40 pp, 8,000 paths | 6.55× |
| Statistical efficiency advantage vs. antithetics, same runtime test | +26.5% (point estimate) |

The runtime advantage is state-dependent: antithetic variates remained more efficient at the closer-to-barrier states tested. These results concern specified simulated Heston configurations and are not a universal performance guarantee.

## Interactive Pricing Data Lab

The browser-based lab extends the workflow to a stored calibrated local stochastic volatility (LSV) model. It compares pricing methods across common sampled states, supports targeted sampling by barrier distance, reports statistical precision and runtime, and exports generated datasets in CSV format. Large generations may require several minutes; computation runs locally in the visitor’s browser.

## Author

**El Mehdi Mhaidi** — Master in Finance, emlyon business school · December 2026

Research project for educational and analytical purposes. The repository provides the research paper and interactive lab, including its embedded calibrated numerical inputs and pre-trained weights; it is not a complete training-code release.
