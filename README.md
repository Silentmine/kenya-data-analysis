# How Kenya changed since 1960

Six findings from real World Bank data about Kenya, each with one chart. Made with Python, pandas and matplotlib.

![Electricity in towns and rural areas](charts/3_electricity.png)

**In 2015, 29% of people in rural Kenya had electricity. By 2024 it was 67%.** The rural line has been flat since 2021, though, and about a third of rural people still have no power.

## The other five findings

**Far fewer children die young.** Deaths before the age of five fell from 197 per 1,000 births in 1960 to 39 in 2024. The rate rose again from the late 1980s to 1994 before it came down for good.

![Deaths before age five](charts/1_child_deaths.png)

**Life expectancy fell for twelve years.** It dropped from 61 years in 1985 to 55 in 1997, while HIV spread to about 1 in 10 adults. It took until 2010 to recover, and is now 64.

![Life expectancy and HIV](charts/2_life_expectancy_hiv.png)

**A phone does not mean internet.** There are 126 mobile lines for every 100 people, but only 35% of people use the internet.

![Mobile lines and internet use](charts/4_phones_internet.png)

**Kenyans abroad send home more than tourists spend.** Money sent home passed tourism for good in 2016 and reached $5.1 billion in 2025. The tourism numbers stop in 2019.

![Money sent home and tourism](charts/5_money_from_abroad.png)

**Income rose, but poverty did not fall.** From 2015 to 2022, income per person grew 17% after inflation. The share of people living on less than $3 a day went from 37.7% to 45.5%.

![Income and poverty](charts/6_income_poverty.png)

## What these charts can't tell you

- **They don't prove causes.** HIV and life expectancy moved together, and the link is well known, but this data alone does not prove it.
- **Poverty is only measured in survey years.** There are 8 surveys since 1992, Covid falls in the middle of the latest ones, and different surveys are not perfectly comparable.
- **Some early numbers jump around.** Rural electricity reads 20% in 2008, 7% in 2010 and 26% in 2011, so I don't read much into any single early year.
- **Many of the figures are estimates,** such as HIV and child deaths, and the World Bank updates them over time.

## What's in here

| File | What it is |
|---|---|
| [notebooks/01_explore.ipynb](notebooks/01_explore.ipynb) | A first look at the raw file: its size, its columns and an empty column to drop |
| [notebooks/02_how_kenya_changed.ipynb](notebooks/02_how_kenya_changed.ipynb) | The six questions, the code and the charts. Every number above is in here |
| [data/kenya_worldbank.csv](data/kenya_worldbank.csv) | 1,498 measures about Kenya, from 1960 to 2025 |
| [charts/](charts) | The charts as pictures |

## Run it yourself

On Windows, with Python installed:

```
git clone https://github.com/Silentmine/kenya-data-analysis.git
cd kenya-data-analysis
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
jupyter notebook notebooks/02_how_kenya_changed.ipynb
```

On Mac or Linux, use `source venv/bin/activate` instead of the fourth line.

## Data

[World Bank, World Development Indicators](https://data.worldbank.org/country/kenya), file last updated 11 November 2026. The World Bank shares it under the [CC BY 4.0 licence](https://creativecommons.org/licenses/by/4.0/).

Made by Jacob Mutungwa · [LinkedIn](https://www.linkedin.com/in/jacob-mutungwa-6a92b63b5)
