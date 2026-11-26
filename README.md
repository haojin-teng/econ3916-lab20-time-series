# Decomposing Economic Time Series

## Objective
I decomposed U.S. economic time series from FRED into trend, seasonal and residual parts, tested them for stationarity, and looked for structural breaks.

## Methodology
- Pulled U.S. retail sales, not seasonally adjusted (RSXFSN, 322 months), and real GDP (GDPC1, from 1990) with fredapi.
- Ran a classical multiplicative decomposition of retail sales.
- Ran STL on log retail sales with outliers downweighted.
- Tested GDP for stationarity with ADF and KPSS, in levels and after first-differencing.
- Found structural breaks in quarterly GDP growth with PELT (ruptures, rbf cost, penalty 1).
- Wrote a function, seasonal_index(), that rebuilds the classical seasonal factors with pandas.

## Key Findings
- December had the highest seasonal factor (1.1465); February had the lowest (0.8885).
- The residual standard deviation was 0.0236 for STL and 0.0204 for classical decomposition.
- The ADF/KPSS table said GDP is non-stationary in levels and stationary after first-differencing.
- PELT found breaks at 1991-04-01, 2000-01-01, 2020-01-01 and 2021-04-01.
- December's seasonal factor fell from 1.1637 in 2000-2009 to 1.1274 in 2015-2024.
