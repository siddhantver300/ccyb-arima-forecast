 Countercyclical Capital Buffer (CCyB) Forecasting using ARIMA

This project focuses on analyzing and forecasting the Countercyclical Capital Buffer (CCyB) using time series modeling techniques. Grounded in the Basel III framework, the study explores how macroeconomic and financial indicators such as credit growth and GDP can be used to assess systemic financial risk and guide capital buffer decisions. The goal is to understand the relationship between economic cycles and financial stability, and to generate short-term forecasts of CCyB trends.

The analysis uses macroeconomic data related to Serbia, including credit growth indicators, GDP data, and other financial variables. These datasets are organized into structured folders, with raw data preserved separately from processed data used in modeling. This ensures clarity and reproducibility of the analysis.

The methodology follows a standard time series econometric approach. It begins with data preprocessing and transformation, followed by stationarity testing using the Augmented Dickey-Fuller (ADF) test. Differencing is applied where necessary to remove trends and achieve stationarity. An ARIMA (p, d, q) model is then selected and fitted to the data, and forecasts are generated based on the model. The results provide insights into trends in CCyB and their relationship with macro-financial indicators.

The project is implemented in R using packages such as forecast, tseries, tidyverse, and ggplot2. It is structured as a reproducible workflow using an R Markdown file, allowing the entire analysis from data processing to forecasting to be executed in a single document.

This work represents an independent reconstruction and exploration of ARIMA-based forecasting techniques. While inspired by an existing GitHub implementation, the project was rebuilt to deepen understanding of time series modeling and macroprudential policy. The process involved implementing the modeling steps, interpreting results, and organizing the workflow into a clear and reproducible format.

All datasets required to run the project are included in the repository, and the analysis can be reproduced by running the provided R Markdown file. Future improvements may include extending the model to SARIMA to account for seasonality, comparing results with alternative econometric models such as VAR, incorporating additional macroeconomic variables, and evaluating forecast accuracy using metrics like RMSE and MAE.
