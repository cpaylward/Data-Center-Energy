# Data-Center-Energy

DATA 303 final project by Conner Aylward and Carlos Shimabukuro. Our question is whether data centers are raising residential electricity prices in Virginia.

Website: https://cpaylward.github.io/Data-Center-Energy/

## Data

All data comes from the U.S. Energy Information Administration (EIA). The raw files are in `data/raw` and the cleaned files are in `data/clean`.

- `HS861 1990-2009.xlsx` and `HS861 2010-.xlsx`: annual sales and revenue by state and sector (EIA-861)
- `HS861M 1990-2009.xlsx` and `HS861M 2010-.xlsx`: monthly sales and revenue by state (EIA-861M)
- `Sales_Ult_Cust_2015.xlsx` to `Sales_Ult_Cust_2025.xlsx`: annual sales by utility (EIA-861)

## How to reproduce

Open Jupyter from the main project folder so the `data/` paths work, then run each notebook top to bottom in this order.

1. `annual_analysis.ipynb` makes `data/clean/annual_sales.csv`
2. `utility_analysis.ipynb` makes `data/clean/utility_prices_va.csv`
3. `monthly_analysis.ipynb` makes `data/clean/monthly_eia861m_clean.csv`
4. `fig1_fig4.ipynb` makes Figures 1 and 5 (`Images/fig1.html`, `Images/fig4.html`)
5. `fig2_fig3.ipynb` makes Figures 2, 3, and 4 (`Images/fig2.html`, `Images/fig2b.html`, `Images/fig3.html`)

The website pages are `index.html`, `data.html`, `findings.html`, and `references.html`.

## Who did what

**Carlos Shimabukuro**
- Site layout, navigation, and `css/styles.css`
- `annual_analysis.ipynb` (annual sales data)
- `fig2_fig3.ipynb` (Figures 2, 3, and 4)
- Findings text for Figures 2, 3, and 4, Limitations, and Conclusion

**Conner Aylward**
- `utility_analysis.ipynb` (utility price data)
- `monthly_analysis.ipynb` (monthly data)
- `fig1_fig4.ipynb` (Figures 1 and 5)
- Home and Data page text, the Ashburn image, and References
- Findings text for Figures 1 and 5

## Packages

pandas, plotly, matplotlib, openpyxl (for reading the Excel files)