# Hotel Bookings Monitoring & Analysis

An interactive Power BI dashboard that monitors hotel revenue, cancellations, guests, room operations, and a short-term bookings forecast for two hotels in Portugal.

This project was developed by **Team 3** as part of the **Digital Egypt Pioneers Initiative (DEPI) 2026**.

**Live demo:** https://radwa682.github.io/hbma-t3-7k4p/

The live demo is a public web showcase of the five dashboard pages, their KPIs, key findings, and Bello sample questions. The full interactive Power BI report, with live slicers and Bello, is the `.pbix` file in the `power-bi` folder below.

## Project Overview

Hotels lose revenue when guests cancel bookings and rooms remain empty. This project explores where, when, and how much revenue is lost, while also examining guest behaviour, market segments, room operations, and expected future performance.

The dashboard is designed for both technical and non-technical users. It combines clear KPI cards, interactive filters, visual analysis, and **Bello**, a built-in AI assistant that explains the charts in plain English.

## Dataset

- **Source:** [Hotel Booking Demand dataset on Kaggle](https://www.kaggle.com/datasets/jessemostipak/hotel-booking-demand)
- **Original study:** Antonio, Almeida, and Nunes, published in *Data in Brief* (2019)
- **Licence:** CC BY 4.0
- **Hotels:** City Hotel and Resort Hotel, Portugal
- **Period:** July 2015 to August 2017
- **Original size:** 119,390 bookings and 32 columns
- **Cleaned size:** 118,563 bookings and 35 columns

Each row represents one hotel booking. The dataset does not contain an original booking ID, so possible duplicate bookings were marked rather than automatically deleted.

## Dashboard Pages

The report contains a home page and five analytical pages.

| Page | Purpose | Main KPIs |
|---|---|---|
| **Home** | Introduces the project and provides animated navigation cards for every report page | — |
| **Revenue & Performance** | Tracks revenue, confirmed bookings, pricing, and length of stay | Total Revenue: **26M** · Confirmed Bookings: **74.4K** · Average ADR: **103.1** · Average Stay: **3.42 nights** |
| **Cancellations & Risk** | Measures cancellation behaviour and the revenue exposed to cancellation risk | Cancellation Rate: **37.3%** · Cancelled Bookings: **44K** · Lost Revenue: **16.7M** · Average Cancelled Lead Time: **145 days** |
| **Guests & Markets** | Analyses guest countries, meal plans, families, repeat guests, and special requests | Total Guests: **145K** · Repeat Guest Rate: **3.0%** · Family Bookings: **7.8%** · Average Special Requests: **0.57** |
| **Rooms & Operations** | Reviews room changes, waiting lists, parking requests, and booking changes | Room Change Rate: **12.2%** · Average Waiting Days: **2.3** · Parking Request Rate: **6.2%** · Average Booking Changes: **0.22** |
| **September 2017 Forecast** | Estimates bookings and revenue for the month after the available data ends | Forecast Bookings: **3,358** · Forecast Revenue: **1.47M** · Revenue Range: **1.09M–1.82M** · Revenue at Risk: **929K** |

In total, the dashboard contains **20 charts**, **20 KPI cards**, and interactive slicers on the report pages.

## Key Findings

- Revenue peaks during the summer, with August the strongest month in both 2016 and 2017.
- Room types A and D generate approximately three quarters of total revenue.
- Most guests come from Portugal, the United Kingdom, and France.
- Travel agencies and tour operators represent a major booking channel and also have high cancellation levels.
- Direct bookings cancel considerably less than agency bookings.
- Non-refundable deposit bookings show an unexpectedly high cancellation rate of approximately 99%. The dashboard presents this as a finding that requires investigation, not as proof of a causal relationship.
- Repeat guests represent only about 3% of bookings, indicating an opportunity to improve guest loyalty.

## Meet Bello: The Built-In AI Assistant

**Bello** is an AI assistant embedded in every report page. It helps users understand the dashboard without needing advanced data-analysis experience.

Bello can:

- Answer questions about the page currently being viewed.
- Consider the filters selected by the user.
- Explain charts and KPIs in plain English.
- Suggest useful questions for each dashboard page.
- Highlight the chart used to produce an answer through an animated mini-Bello that flies to the relevant visual.

Example questions include:

- What drives cancellations?
- How much revenue is at risk?
- Which hotel earns more?
- Where do most guests come from?
- How often do guests change rooms?
- Which days are expected to be busiest in September 2017?

> Bello's answers are generated from the report data and should be reviewed against the dashboard before being shared or used for decisions.

## Forecast Method

The September 2017 forecast uses September 2016 as the baseline, applies a growth factor of 1.00, and distributes the expected bookings across the days of the month using the weekday pattern.

Backtesting on March to August 2017 produced an average error of:

- **3.3%** for bookings
- **6.5%** for revenue

Cancellation and revenue-at-risk figures are separate estimates based on the previous 12 months and should be treated as approximate.

## KPI Definitions

- **Revenue:** ADR multiplied by the number of nights, calculated only for bookings that were not cancelled.
- **Lost Revenue:** ADR multiplied by the number of nights for cancelled bookings.
- **ADR:** Average Daily Rate, calculated across paid, non-cancelled bookings.
- **Lead Time:** The number of days between making a booking and the arrival date.
- **Cancellation Rate:** Cancelled bookings divided by total bookings.

## Tools and Technologies

| Area | Tools |
|---|---|
| Data cleaning and analysis | Python, pandas, matplotlib, Google Colab |
| Dashboard | Microsoft Power BI Desktop, DAX |
| Forecast | Microsoft Excel with linked formulas |
| Custom visual | TypeScript |
| AI assistant | Google Gemini API |
| Version control | GitHub |
| Documentation | PDF project documentation |

## Repository Contents

```text
hbma-t3-7k4p/
├── index.html
├── README.md
└── power-bi/
    └── Hotel_Bookings_Monitoring_and_Analysis.pbix
```

Only the live-demo page (`index.html`), this README, and the Power BI report are included in the public repository. The original working folders, intermediate files, and private project materials are not published here.

## How to Open the Dashboard

1. Download the `.pbix` file from the `power-bi` folder.
2. Open it using **Microsoft Power BI Desktop**.
3. Start from the **Home** page.
4. Select a report card to open one of the analytical pages.
5. Use the slicers at the top of each page to filter the KPIs and charts.
6. Use Bello's suggested questions or type a question to receive a plain-English explanation.

## Data Preparation Highlights

- Missing values were handled without deleting rows unnecessarily.
- Possible duplicate bookings were marked with an `is_duplicate` flag because the source data has no booking ID.
- Illogical bookings and extreme ADR outliers were removed and documented.
- Zero-price bookings were classified using an `adr_status` field.
- Removed records were preserved separately during the cleaning process for transparency and review.

## Limitations

- The dataset covers only two hotels and approximately two years.
- There is no original booking ID, so exact duplicate bookings cannot be confirmed.
- The unusually high cancellation rate for non-refundable deposits requires further investigation.
- Some zero-ADR bookings do not have a clear explanation.
- The forecast is an estimate and does not precisely model future cancellations.

## Future Work

- Build a cancellation prediction model while excluding final-status fields that would cause data leakage.
- Add more years of data and additional hotels.
- Investigate the non-refundable deposit anomaly.
- Expand Bello with more guided analysis and recommendations.
- Publish the dashboard through Power BI Service for easier access.

## Team

| Member | Role | Responsibility |
|---|---|---|
| Radwa Mohamed Saad Eldin Eladawy | Team Leader | Gathering deliverables and building the dashboard |
| Mortada Mohamed Abdulsamad Ayyad | Data Cleaning | Cleaning the dataset with Python |
| Mohamed Aboelmagd Aboelmaaty Omar | Analysis and Forecast | Analysis questions and the forecast page |
| Aliaa Mohamed Salama Mohamed | Chart Design | Selecting and designing charts for each page |
| Sara Saied Abdelmageed Amer | Chart Design | Selecting and designing charts for each page |
| Sohila Shaban Ramadan Gomaa | KPIs and Filters | Calculating KPIs and applying filters on each page |

## Acknowledgements

This project was completed as part of the **Digital Egypt Pioneers Initiative (DEPI) 2026**.

Dataset credit: Antonio, N., Almeida, A., and Nunes, L. (2019). *Hotel booking demand datasets*. *Data in Brief*.
