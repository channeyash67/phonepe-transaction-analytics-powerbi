# PhonePe Transaction & User Growth Analytics Dashboard

An interactive Microsoft Power BI dashboard analyzing payment volumes, transaction values, user growth, age-segment contributions, weekday vs. weekend usage, and monthly failed/pending trends.

## Key Metrics (Overview)
- **Total Transactions:** 300K (8.97% MoM)
- **Total Transaction Value:** 3.47bn (8.98% MoM)
- **Unique Users:** 108K
- **Success Rate:** 96.00%

## Key Insights
- **Monthly Trend:** Activity peaks in **July** and dips to its lowest point in **February**, while overall MoM growth holds steady at **8.97%** (volume) and **8.98%** (value).
- **Age Segments:** Middle Aged Adults lead with **45.22K**, followed by Young Adults (**24.96K**), Older Adults (**20.09K**), and Youth (**17.38K**).
- **Day-of-Week Split:** Weekday transactions account for **215K** vs. **85K** on weekends (**300K** total).
- **Service Mix:** **Loans** drive the highest transaction value compared to Insurance, Money Transfer, and Recharge Bills.
- **Top Users & Reliability:** **Michael Smith** leads the Top 5 users by transaction value (followed by Jennifer Williams, Michael Brown, Christopher Brown, and Michael Jones). Monthly **Failed vs. Pending** tracking across Jan–Dec highlights a **96.00%** overall success rate.

## Tools & Features
- **Microsoft Power BI:** Interactive slicers (Month, Payment Status), KPI cards with sparklines, donut/bar/combo visuals, and custom tooltips.
- **Power Query & Data Modeling:** Data cleaning, transformations, age-segment grouping, and calendar/date modeling (`All Transactions`, `All Users`, `Date_table`).
- **DAX:** MoM growth measures, transaction totals, success rate calculations, and dynamic aggregations.

## Dashboard Preview
![PhonePe Transaction & User Growth Analytics Dashboard](Screenshot/Phonepe.png)

## Repository Contents
- `Screenshot/Phonepe.png` – Dashboard preview screenshot
- `PhonePe_Transaction_Analytics.pbix` – Power BI report file