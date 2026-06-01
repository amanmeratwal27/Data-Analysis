# Data-Analysis
📊 Crypto Market Sentiment Analysis
A data analysis project that explores the relationship between daily trading PnL (Profit & Loss) and the Fear & Greed Index in crypto markets. This notebook merges historical trade data with market sentiment data to uncover patterns and correlations.

🧠 Objective
To analyze how crypto market sentiment (Fear vs. Greed) impacts daily trading performance — helping traders understand whether emotional market conditions influence profitability.

📁 Dataset
The project uses two CSV datasets:
FileDescriptionhistorical_data.csvHistorical trade data with timestamps and closed PnL valuesfear_greed_index.csvDaily Fear & Greed Index with sentiment classification and numeric values

🔧 Tech Stack

Python 3
Pandas — data manipulation and merging
NumPy — numerical operations
Matplotlib — custom visualizations
Seaborn — statistical charts and heatmaps


📂 Project Structure
├── Crypto_Market_Sentiment_Analysis.ipynb
├── historical_data.csv
├── fear_greed_index.csv
└── README.md

📈 Analysis Workflow

Data Loading — Load historical trade data and Fear & Greed Index from CSV files
Data Cleaning — Standardize column names, parse dates, handle nulls
Feature Engineering — Aggregate daily PnL from trade-level records
Merging Datasets — Join daily PnL with sentiment data on the date column
Exploratory Analysis — Correlation analysis between PnL and Fear & Greed value
Visualization — Multiple charts to reveal patterns across sentiment categories


📊 Visualizations
ChartDescriptionBar PlotAverage Daily PnL by Sentiment (Fear / Neutral / Greed)Box PlotPnL distribution spread across sentiment categoriesDual-Axis Line ChartDaily PnL vs. Fear & Greed Index over timeCorrelation HeatmapCorrelation between PnL and Fear & Greed valuesCumulative PnL ChartRunning total of PnL performance over time
