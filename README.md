# econ3916-lab20-time-series
# Decomposing Economic Time Series

## Objective
The objective of this lab was to decompose economic time series, test for stationarity, and identify structural breaks using real economic data from FRED.

## Methodology
- I used fredapi to pull 322 months of U.S. retail sales data (RSXFSN) and real GDP data (GDPC1) starting in 1990.
- I ran a classical multiplicative decomposition of retail sales to separate the trend, seasonal, and residual components.
- I used STL decomposition on log retail sales with outliers downweighted and compared the residual standard deviations of both methods.
- I used ADF and KPSS tests to test GDP for stationarity before and after first-differencing.
- I used PELT through the ruptures library with the rbf cost model and a penalty of 1 to identify structural breaks in quarterly GDP growth.
- I completed the seasonal_index() function using pandas to recreate the classical seasonal factors and compare seasonality across different time periods.
- For the bonus, I analyzed Boston home prices and identified structural breaks.

## Key Findings
- December had the highest seasonal factor at 1.1465, while February had the lowest at 0.8885.
- STL had a residual standard deviation of 0.0236, compared to 0.0204 for classical decomposition.
- Both stationarity tests indicated that GDP was non-stationary in levels but stationary after first-differencing.
- PELT identified four structural breaks in quarterly GDP growth: April 1991, January 2000, January 2020, and April 2021.
- My seasonal_index() function passed the required check. December's seasonal factor decreased from 1.1637 in 2000-2009 to 1.1274 in 2015-2024, suggesting that the seasonal increase in December retail sales became less pronounced over time.
- For the bonus, I identified seven structural breaks in Boston home prices: September 2001, February 2002, June 2005, December 2012, January 2020, July 2022, and December 2022.
