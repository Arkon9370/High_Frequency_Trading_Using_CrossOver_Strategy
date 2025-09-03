High-Frequency Trading Using Crossover Strategy
===============================================

This project provides a backtesting simulation for a high-frequency trading (HFT) strategy based on a simple moving average (SMA) crossover. It uses real stock data for the NIFTY 50 index (^NSEI) from Yahoo Finance, demonstrating how to implement and evaluate a trading algorithm in Python.

Overview
--------

The core of this project is a classic crossover trading strategy, where trading signals are generated based on the relationship between two moving averages of different lengths: a short-term "fast" moving average and a long-term "slow" moving average.

*   **Buy Signal**: A "buy" signal is generated when the short-term moving average crosses above the long-term moving average. This suggests that the stock's momentum is shifting upwards.
    
*   **Sell Signal**: A "sell" signal is generated when the short-term moving average crosses below the long-term moving average, indicating a potential downward trend.
    

This backtest simulates the execution of these trades over a specified period, allowing for an evaluation of the strategy's profitability.

Workflow
--------

The project follows a structured workflow to download data, implement the strategy, and analyze the results:

1.  **Data Retrieval**: Real historical stock data for the NIFTY 50 index is downloaded using the yfinance library for the period from January 1, 2023, to January 1, 2024.
    
2.  **Strategy Definition**: The crossover strategy is defined using a short moving average window of 20 days and a long moving average window of 50 days.
    
3.  **Signal Generation**:
    
    *   The short and long moving averages are calculated based on the daily closing prices.
        
    *   Buy and sell signals are generated based on when the short moving average crosses above or below the long moving average, respectively.
        
4.  **Trading Simulation**:
    
    *   The simulation starts with an initial balance of 10,000,000.
        
    *   Trades are executed based on the generated signals. When a "buy" signal occurs, the simulation uses the available balance to purchase the maximum possible number of shares. When a "sell" signal occurs, all currently held shares are sold.
        
5.  **Performance Calculation**: At the end of the simulation period, the final portfolio value is calculated by adding the remaining cash balance to the market value of any shares still held.
    
6.  **Visualization and Results**:
    
    *   The backtest results, including the initial and final balances and the total profit/loss percentage, are printed to the console.
        
    *   A plot is generated to visualize the NIFTY 50's closing price, the short and long moving averages, and the exact points where buy and sell signals were generated.
        

Prerequisites
-------------

*   Python 3.x
    
*   An internet connection to download stock data from Yahoo Finance.
    

Dependencies
------------

The following Python libraries are required for this project and can be installed via pip:

*   numpy
    
*   pandas
    
*   matplotlib
    
*   yfinance
    

How to Use
----------

1.  Ensure you have all the required dependencies installed.
    
2.  Run the code.ipynb notebook in a Jupyter environment.
    
3.  The script will automatically download the necessary data, run the backtest, and display the results and the plot.
    
4.  You can modify the ticker, short\_window, long\_window, and initial\_balance variables to test the strategy on different stocks or with different parameters.
    

### Backtest Results

The backtest for the NIFTY 50 index from January 2, 2023, to December 29, 2023, yielded the following results:

*   **Initial Balance**: 10,000,000.00
    
*   **Final Balance**: 11,151,769.03
    
*   **Total Profit/Loss**: 1,151,769.03 (11.52%)