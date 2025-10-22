# Email-Account-Analytics
This project focuses on analyzing user engagement and account creation performance using SQL and Looker.
The analysis identifies the Top 10 countries by email activity and account creation to support data-driven decision-making and regional performance insights.

**Methods Used**

* CTE (Common Table Expressions) – for clean and modular query design

* Query Optimization – to improve performance and readability

* UNION – to combine multiple datasets

* DENSE_RANK() – to rank countries based on total email and account activity

**Key Metrics**

* total_country_message_cnt – total number of email messages per country

* total_country_account_cnt – total number of new accounts per country

The final analysis highlights the Top 10 countries for both metrics.

**Tools & Technologies**

* SQL – core analytical logic

* Looker Studio – for data visualization and interactive dashboards

* Google BigQuery – as the main data warehouse

**Visualization**

The analytical results were visualized in Looker Studio, where dynamic charts and dashboards were built to compare email and account creation trends across countries.
[Dashboard](https://lookerstudio.google.com/u/0/reporting/0212fc85-13dd-4735-aed6-b8a9ef05f15d/page/tEnnC/edit)

**Insights**

The highest engagement and account creation rates were concentrated in a few key regions(United States, India and Canada).

Ranking analysis helped identify underperforming markets for further investigation.
