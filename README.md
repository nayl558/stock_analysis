<h1>Stock Price Adjustment Analysis</h1>

A Python-based financial data analysis project focused on calculating adjusted stock prices using dividend payouts, stock splits/dividends and other corporate actions.

This project processes raw stock data exported from Bloomberg Terminal and reproduces adjusted closing prices with a low margin of error compared to actual adjusted market data.

<h2>Tech Stack</h2>

- Python
- pandas
- numpy
- matplotlib


<h2>Sample Analysis</h2>

The project compares:

- Raw Closing Prices
- Calculated Adjusted Prices
- Actual Adjusted Prices

Graphs were generated for multiple equities to validate adjustment calculations and observe the effects of dividends and stock splits over time.

<h2>Results</h2>

The calculated adjusted prices were generally within approximately 1% of the actual adjusted closing prices provided in the dataset with some results achieving less than 0.2% error.
