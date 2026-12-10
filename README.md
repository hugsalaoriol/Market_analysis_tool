# Market Analysis Tool

A personal collection of Python scripts to support investing decisions:
downloading company and macroeconomic data, studying valuation models,
and valuing companies.

> This is a learning project. Nothing here is financial advice.

## What's inside

| Part | Status | Description |
|------|--------|-------------|
| Data downloader | Planned | Download company data (prices, financial statements) and macroeconomic data (interest rates, inflation, GDP). |
| Valuation review | Planned | A LaTeX review of valuation models: DCF, multiples, dividend discount model (DDM) and residual income. |
| Valuation script | Planned | Estimate a company's value using the models from the review. |

More ideas will be added over time.

## Project structure

```text
market_tools/        Python code
  data/              data download scripts
  valuation/         valuation models
notebooks/           Jupyter notebooks for exploration
research/            LaTeX review of valuation models
data/                downloaded data (not committed)
tests/               tests for the code
```

## Getting started

### Requirements

- Python 3.10 or newer
- A free FRED API key for macroeconomic data:
  https://fred.stlouisfed.org/docs/api/api_key.html
- A LaTeX distribution (for example TeX Live or MiKTeX) to build the review

### Installation

```bash
git clone https://github.com/hugsalaoriol/Market_analysis_tool.git
cd Market_analysis_tool

python -m venv .venv
source .venv/bin/activate      # on Windows: .venv\Scripts\activate

pip install -r requirements.txt
```

## Usage

Coming soon. Examples will be added here as each script is written.

## Data sources

- [yfinance](https://github.com/ranaroussi/yfinance): company prices and
  financial statements from Yahoo Finance (unofficial, for personal use)
- [FRED](https://fred.stlouisfed.org/): macroeconomic data from the
  Federal Reserve Bank of St. Louis

## License

Apache License 2.0. See [LICENSE](LICENSE).
