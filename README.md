# 🎬 Are Movie Theaters Really Dying?

## Project Overview

Movie theaters are often described as a declining industry. This project investigates whether that perception is supported by historical U.S. box office data.

Using publicly available datasets, I analyzed domestic box office revenue from 1977 through 2025. Rather than looking only at reported revenue, I also adjusted revenue for inflation and population growth to better understand long-term trends.

---

## Project Objectives

This project answers three questions:

1. How has U.S. box office revenue changed over time?
2. How much of that growth is explained by inflation?
3. How has inflation-adjusted box office revenue changed on a per-capita basis?

---

## Data Sources

- **Box Office Mojo**
  - Domestic yearly box office revenue
  - Number of releases
  - Average gross
  - Top yearly release

- **Federal Reserve Economic Data (FRED)**
  - Consumer Price Index (CPI)

- **U.S. Population Data**
  - Annual population estimates

---

## Technologies Used

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

---

## Data Preparation

The project includes several data cleaning and transformation steps:

- Imported multiple CSV datasets
- Cleaned currency and percentage fields
- Converted data types
- Extracted years from date fields
- Calculated annual CPI averages
- Merged datasets
- Created inflation-adjusted revenue
- Calculated inflation-adjusted revenue per U.S. resident

---

## Visualizations

### 1. Historical Box Office Revenue

Displays reported domestic box office revenue from 1977–2025.

---

### 2. Nominal vs. Inflation-Adjusted Revenue

Compares reported revenue against revenue adjusted to 2025 dollars.

---

### 3. Inflation-Adjusted Revenue Per Capita

Shows inflation-adjusted box office revenue divided by the U.S. population to better understand long-term attendance trends.

---

## Key Findings

- Nominal box office revenue increased steadily from the late 1970s through 2019.
- Inflation-adjusted revenue continued to grow through the early 2000s before leveling off.
- Inflation-adjusted revenue per capita gradually declined during the 2010s, suggesting that growth in total revenue was increasingly supported by population growth and higher ticket prices.
- COVID-19 caused a significant disruption that remains visible even after adjusting for inflation and population.

---

## Future Improvements

Potential future enhancements include:

- Adding yearly ticket attendance data
- Adjusting for average ticket price
- Creating an interactive Plotly dashboard
- Performing regression analysis to quantify long-term trends

---

## Author

Clint Green
