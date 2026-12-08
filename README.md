# Stock-market-prediction
ECON 3015A | Programming for Economics and Analytics  
Cal Poly | Fall 2026
## Project Overview
Can daily S&P 500 price and volume data help predict whether the index will close higher on the next trading day? This data is freely available to investors, so I wanted to see whether it contains a useful signal about short-term market direction. I tested a random forest model against a simple baseline model and model that predicts an increase every day.
## Data and Methodology
The original project used the same sp500.csv file, or if unavailable pulled historical S&P 500 data from Yahoo Finance. For my analysis, I used the same sp500.csv file that the instructor provided, which contains daily observations from January 1990 through November 2026. The model uses the current trading day's opening price, high, low, closing price, and volume. The target is whether the next trading day's close is higher than the current day's close.

I used a random forest classifier with 30 decision trees. The historical backtest trained the model on the first 6,000 observations and tested it on the following block of 750 observations. The backtest then ran iterations that expanded the training window to include the next 750 observations, adjusted the model, and repeated the process until all data was used.
## My Contribution
The original stock market project provided the forecasting approach, and the provided starter notebook supplied the baseline model and backtest. I tested whether requiring more observations before a tree could split improved performance. I compared the baseline min_samples_split of 100 with settings of 300 and 500, keeping the other model settings and test dates the same.

I added accuracy and recall to the precision comparison and evaluated all three settings against an always predict upward movement model. I also checked the calculation of the Target variable for five sample rows and verified the date ordering at the first training and testing boundary.
## Results
Precision measures how often an up prediction was correct. Accuracy measures how often the predicted direction was correct across all test observations, regardless of direction. Recall measures the share of actual up days the model correctly identified.

| Approach | Precision | Accuracy | Recall |
| --- | ---: | ---: | ---: |
| Random Forest baseline (min_samples_split=100) | 53.7% | 46.5% | 8.1% |
| Random Forest (min_samples_split=300) | 56.0% | 47.0% | 9.5% |
| Random Forest (min_samples_split=500) | 52.8% | 46.4% | 10.0% |
| Always predict upward movement | 54.1% | 54.1% | 100.0% |

The 300 setting improved all three metrics compared with the baseline model. Its up predictions were correct 56.0% of the time, beating the always predict up benchmark precision by 1.9 percentage points. It identified only 9.5% of actual up days and its overall accuracy was 7.1 percentage points below the always upward prediction model. The 500 setting caught slightly more up days than the 300 model, but had lower precision and accuracy.
## Conclusions and Limitations
The results provide very little evidence that the daily price and volume inputs offered a useful signal about next day S&P 500 direction. The 300 model produced the most reliable up predictions in this backtest, though it missed most actual up days. The simple always predict up model was more accurate overall.

I compared all settings on the same historical test dates. To see whether the precision improvement continues, I would lock the model settings and evaluate them on a later period. I measured the direction of price changes. Determining whether the predictions have value for a trading strategy would also require measuring the size of the price changes, specifying when trades could be executed, and accounting for trading/transaction costs.
## Project Resources
- [Jupyter Notebook](https://github.com/dlaiho/stock-market-prediction/blob/main/Final%20Program%20and%20Analysis.ipynb)
- [Original Project](https://github.com/dlaiho/stock-market-prediction/blob/main/market_prediction%20(original).ipynb)
- [Data Source](https://github.com/dlaiho/stock-market-prediction/blob/main/sp500.csv)

This project was completed as part of ECON 3015A
at California Polytechnic State University.
