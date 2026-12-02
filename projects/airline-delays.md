---
# ---- The card on the Projects page ----
title: Which Airlines Kept Travelers Waiting in 2025?
tag: Excel · Pivot Tables
card-summary: Comparing domestic arrival delays across the six largest U.S. airlines, month by month, with Excel pivot tables.
card-image: images/projects/airline-delays/card.png
color: warm

# ---- The top of the project page ----
eyebrow: INFO 3401 Information Exploration · Solo
summary: Did certain major U.S. airlines consistently experience longer domestic flight arrival delays than their competitors throughout 2025?

meta: Role | Solo project
meta: Methods | Data cleaning, pivot tables, calculated fields, conditional formatting (heat map), sparklines
meta: Tools | Microsoft Excel

# ---- The left side: the two pivot tables, restyled ----
# (the visual itself lives in files/airline-delays.html; every number comes from the workbook)
embed: files/airline-delays.html
link: Download the Excel workbook | files/Airline_Reliability_2025.xlsx
link: Data: BTS On-Time Statistics | https://www.transtats.bts.gov/ot_delay/ot_delaycause1.asp?pn=1
---

**Research question:** Did certain major U.S. airlines consistently experience longer domestic flight arrival delays than their competitors throughout 2025?

## The data

My data comes from the Bureau of Transportation Statistics *"Airline On-Time Statistics and Delay Causes"* dataset. It contains information on different airlines' arrival performance across domestic U.S. airports from 2003- present. The bureau defines a delayed flight as one arriving at least 15 minutes after its scheduled arrival time.

## Data cleaning

First, I organized the data to just contain the relevant information needed to answer my research question.

- Deleted all irrelevant columns, leaving variable **Year, Month, Airline Code, Airline Name, Airport, Total Flights, Delayed Flights,** and **Total Delay Minutes**
- Formatted the data into a table and filtered by Airline code to just include the 6 most popular U.S. airlines: **Alaska, American, Delta, JetBlue, Southwest,** and **United.**

## Total delayed minutes and flights (pivot 1)

Using a pivot table, I found the total amount of delay time, in minutes, for each airline. I also found the total quantity of delayed flights and the total number of domestic flights for each airline.

This pivot table shows American Airlines had the most total delay minutes of 2025- more than 20 million minutes of delayed time- and Alaska had the least with less than 3 million. However, this data is a misrepresentation of the question, because an airline with more total flights will naturally have more delays and delay minutes. American Airlines flew about 740 thousand more domestic flights in 2025 than JetBlue, which this table doesn't account for.

## Calculated fields

The above pivot doesn't properly answer my research question. To manage this, I added two calculated fields to the pivot table; average delay time (total delayed minutes / total delayed flights) and delay rate (number of delayed flights / total number of flights X 100). **Average Delay Duration** tells us how long the average delay for each airline actually lasts, and **Delay Rate** tells us what percentage of total flights for each airline were actually delayed.

With these two fields, I can see that American had the longest delay duration on average (83 minutes), but JetBlue is actually second (76 minutes), with Alaska having the shortest average delay duration (51 minutes). JetBlue had the largest portion of their flights delayed (25.6%), while Delta had the least (19.53%).

## Month comparison (pivot 2)

The above pivot table answers which airlines experienced longer delays overall, but it doesn't tell me whether those delays were consistent throughout the year. To understand this, I used a pivot table to show how each airline experienced delays on a month by month basis. I kept only the Average Delay Duration calculation and changed the pivot table to group by both airline *and* month. Excel performed the average delay duration calculation separately for every airline in every month. Once I had my table, I added a heat map and spark lines over the results to help visualize the metrics.

## Findings

- **American consistently experienced the longest delays.** Among the 6 largest US airlines, American recorded the longest average delay duration in every month of 2025.
- **Alaska consistently experienced the shortest delays.** Alaska has the shortest annual average delay duration among the 6 and the shortest monthly average in 10 months of the year.
- **July experienced the longest delays.** 4 of the 6 airlines experienced their longest monthly average delays in July.

As for the one most important to me (United Airlines gold status member) these tables represent that United isn't immune to long delays but they perform pretty well compared to their competitors and their delays are consistent!

## Limitations

This excel analysis focuses on the frequency and duration of domestic flight arrival delays but does not evaluate cancellations or diversions. As well, differences in airline performance may be due to other factors like routes, airports, weather conditions, and more. So shorter average delays don't necessarily mean that an airline is more reliable than any other.

## Files

- [Download the Excel workbook](files/Airline_Reliability_2025.xlsx) (raw data, cleaned data table, and both pivot tables)
- [Bureau of Transportation Statistics: Airline On-Time Statistics and Delay Causes](https://www.transtats.bts.gov/ot_delay/ot_delaycause1.asp?pn=1)
