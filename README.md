# Trader Performance and Bitcoin Market Sentiment Analysis

## Overview
This repository contains a Jupyter Notebook (`DS.ipynb`) that analyzes the relationship between trader performance (e.g., Profit and Loss - PnL, trade sizes) and Bitcoin market sentiment using the Crypto Fear and Greed Index. The analysis merges two datasets: `fear_greed_index.csv` (daily sentiment scores and classifications) and `historical_data.csv` (trader transaction data). The notebook performs data preprocessing, merging, exploratory analysis, visualizations, and correlation analysis to uncover insights into how market sentiment influences trading behavior.

## Datasets
- **fear_greed_index.csv**: Contains daily sentiment data from 2018 to May 2025, with columns:
  - `timestamp`: Unix timestamp (seconds).
  - `value`: Fear and Greed Index score (0–100).
  - `classification`: Sentiment category (`Extreme Fear`, `Fear`, `Neutral`, `Greed`, `Extreme Greed`).
  - `date`: Date in `YYYY-MM-DD` format.
- **historical_data.csv**: Contains trader transaction data from December 2024 to April 2025, with columns:
  - `Account`, `Coin`, `Execution Price`, `Size Tokens`, `Size USD`, `Side`, `Timestamp IST` (format: `DD-MM-YYYY HH:MM`), `Start Position`, `Direction`, `Closed PnL`, `Transaction Hash`, `Order ID`, `Crossed`, `Fee`, `Trade ID`, `Timestamp` (Unix milliseconds).

## Setup Instructions
### Prerequisites
- **Environment**: Google Colab (recommended) or a local Python environment.
- **Python Version**: Python 3.6+.
- **Required Libraries**:
  - `pandas`
  - `numpy`
  - `matplotlib`
  - `seaborn`
  - `google.colab` (for Colab-specific functionality like Google Drive mounting and file downloads).

### Installation
1. **Google Colab Setup**:
   - Open [Google Colab](https://colab.research.google.com/).
   - Upload `DS.ipynb` to your Colab environment or open it directly from Google Drive.
   - Install required libraries (pre-installed in Colab, but verify):
     ```bash
     !pip install pandas numpy matplotlib seaborn
     ```
   - Mount Google Drive to access datasets:
     ```python
     from google.colab import drive
     drive.mount('/content/drive')
     ```

2. **Local Setup** (if not using Colab):
   - Install Python 3.6+ from [python.org](https://www.python.org/).
   - Install dependencies:
     ```bash
     pip install pandas numpy matplotlib seaborn
     ```
   - Place `DS.ipynb`, `fear_greed_index.csv`, and `historical_data.csv` in your working directory.

3. **Dataset Placement**:
   - In Colab: Upload `fear_greed_index.csv` and `historical_data.csv` to `/content/drive/MyDrive/DS/` or adjust the file paths in the notebook.
   - Locally: Place datasets in the same directory as `DS.ipynb` or update the file paths in the code (e.g., change `/content/drive/MyDrive/DS/` to your local path).

### Running the Notebook
1. Open `DS.ipynb` in Google Colab or a local Jupyter environment (`jupyter notebook DS.ipynb`).
2. Ensure datasets are accessible at the specified paths:
   - Default: `/content/drive/MyDrive/DS/fear_greed_index.csv` and `/content/drive/MyDrive/DS/historical_data.csv`.
   - Update paths in the notebook if datasets are stored elsewhere:
     ```python
     sentiment_df = pd.read_csv('path/to/fear_greed_index.csv')
     trader_df = pd.read_csv('path/to/historical_data.csv')
     ```
3. Run all cells sequentially. The notebook includes:
   - Data loading and preprocessing (date conversion, column renaming).
   - Merging datasets on `Date` (inner join).
   - Feature creation (`closedPnL`, `size_usd`).
   - Exploratory analysis (average PnL, trade size, trade count by sentiment).
   - Visualizations (bar plots, box plots, correlation heatmap).
   - Saving the merged dataset to `/content/Merged_Trader_Sentiment_Data.csv`.

## Notes
- **Output File**: The merged dataset is saved as `Merged_Trader_Sentiment_Data.csv` in the `/content` directory (Colab) or your working directory (local). To download in Colab:
  ```python
  from google.colab import files
  files.download('/content/Merged_Trader_Sentiment_Data.csv')
  ```
  Alternatively, save to Google Drive:
  ```python
  !cp /content/Merged_Trader_Sentiment_Data.csv /content/drive/MyDrive/DS/
  ```
- **Temporary Storage**: Files in `/content` are deleted after the Colab session ends (12–24 hours). Download or move important files to Google Drive.
- **Empty Merge**: If the merged DataFrame is empty, check date ranges for overlap (Dec 2024–Apr 2025 for `historical_data.csv`, 2018–May 2025 for `fear_greed_index.csv`). Use a left join (`how='left'`) to diagnose missing matches:
  ```python
  merged_df = pd.merge(trader_df, sentiment_df, on='Date', how='left')
  print("Missing Classification values:", merged_df['Classification'].isna().sum())
  ```
- **Date Formats**: Ensure `Timestamp IST` (DD-MM-YYYY HH:MM) and `date` (YYYY-MM-DD) are correctly parsed. Invalid dates are coerced to `NaT`, which may reduce merge results.
- **Missing Columns**: The notebook assumes `leverage` is absent and uses `Size USD` instead of `size`. Update the code if additional columns are available.
- **Visualizations**: Plots use the `ggplot` style and a consistent sentiment order (`Extreme Fear`, `Fear`, `Neutral`, `Greed`, `Extreme Greed`). Adjust `figsize` or other parameters for better readability if needed.
- **Performance**: The notebook is lightweight but may take a few seconds for visualizations, especially with large datasets. Ensure sufficient memory in Colab (standard VMs suffice).

## Troubleshooting
- **FileNotFoundError**: Verify dataset paths. Upload files to `/content/drive/MyDrive/DS/` or adjust paths in the notebook.
- **KeyError: 'Classification'**: Ensure `sentiment_df['classification']` is renamed to `Classification`. Check merge output with `print(merged_df.columns)`.
- **Empty DataFrame**: Inspect date ranges (`print(sentiment_df['Date'].min(), sentiment_df['Date'].max())`) and missing dates (`print(sentiment_df['Date'].isna().sum())`).
- **Visualization Issues**: Ensure `matplotlib` and `seaborn` are installed. Restart the kernel if plots don’t display.
- **Colab Session Timeout**: Save outputs to Google Drive to persist data across sessions.

## Additional Notes
- **Dataset Limitations**: The analysis covers a limited time frame (Dec 2024–Apr 2025 for trader data). Extend the dataset for broader insights.
- **Sentiment Context**: The Fear and Greed Index (as of October 24, 2025, value 30 - Fear) reflects market emotions, influencing trader behavior. Combine with other indicators for robust strategies.
- **Scalability**: For larger datasets, consider optimizing with `dask` or filtering to specific date ranges.
- **Future Enhancements**: Incorporate real-time sentiment data via APIs or add technical indicators (e.g., RSI, moving averages) for deeper analysis.

## Contact
For issues or questions, contact the repository maintainer or refer to the notebook's comments for detailed explanations.