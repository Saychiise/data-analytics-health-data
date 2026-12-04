# data-analytics-health-data
# Ebola Outbreak Analysis (2014–2016)

![Ebola outbreak analysis banner](images/banner_1.gif)

A data analytics project on the West African Ebola outbreak, using WHO case and death reports from **August 2014 to March 2016**. Made by a team of 2 as a requirement for our Data Analytics subject.

**[Open the interactive notebook in Google Colab](https://colab.research.google.com/drive/1MhJqIAVqks3Ml9tfvAAbrBr2eCLhSSg8?usp=sharing)** 

## Research question

How big was the Ebola outbreak, where did it happen, how deadly was it, and when did it fade?

## Dataset

- **Source:** [Ebola dataset on Kaggle](https://www.kaggle.com/datasets/kingburrito666/ebola-cases?select=ebola.csv), based on WHO situation reports
- **Size:** 17,585 rows, 4 columns (Indicator, Country, Date, value)
- **Coverage:** 12 country series, 36 indicators, 259 reporting dates

## Tools

- **Python:** Pandas, NumPy, SciPy (chi-square and Fisher's exact tests)
- **Visualization:** Plotly (interactive and 3D charts), custom HTML/CSS tables
- **Environment:** Google Colab / Jupyter Notebook

## Workflow

1. **Data understanding:** column types, numeric summary, rows per country and indicator
2. **Data cleaning:** checked missing values and duplicates (none), tidied text, converted dates, set aside two extra reporting series, and reshaped the data to one row per country and date
3. **Outlier and integrity checks:** IQR rule, dips in cumulative counts, and a one-off batch update on 29 Oct 2014
4. **Analysis:** cases, deaths and fatality rate by country; outbreak timelines; hypothesis tests; case types; spread and fade
5. **Visualization:** 7 interactive charts, including a heatmap, a 3D donut and 3D bars
6. **Insights:** findings, limitations and next steps

## Key findings

- **28,628 cases and 11,312 deaths** were reported in 10 countries, so **39.5%** of reported cases died.
- **Sierra Leone (14,122), Liberia (10,666) and Guinea (3,804)** held **99.9%** of all cases.
- **Liberia** had the most deaths (4,806), and **Guinea** had the highest fatality rate (**67%**).
- The fatality rates of the three countries (28%, 45%, 67%) are **significantly different** (p < 0.001).
- **October 2014** was the worst month, with 6,993 new cases. No new cases appear in the last 4 months of the data.
- Each major outbreak **doubled in 24–40 days**. Sierra Leone had the sharpest peak, with 847 new cases in one week.

## Limitations

- Cumulative counts sometimes go down (51 times) because cases were reclassified.
- The 7 smaller countries had 20 cases or fewer each, which is too few to compare their fatality rates reliably.
- Many early cases were only *suspected*, so these are reported counts, not confirmed totals.

## How to run

1. Open the notebook in Google Colab using the link above.
2. Download `ebola.csv` from Kaggle.
3. Run all cells. The notebook will ask you to upload the CSV.

## Team
Saychiise: Data sourcing, data cleaning and initial analysis. Built the first version of the charts and the notebook's red visual theme.
Shanliah Snow Basas: Refinement and interactive visualization. Polished the notebook's design and turned the charts into interactive Plotly visuals. 
## 👥 Team

- **Saychiise**: PASTE_YOUR_ROLE_HERE
- **PASTE_PARTNER_NAME_HERE**: PASTE_THEIR_ROLE_HERE
