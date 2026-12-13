# Edmonton 311 Service Requests: When, Where, and How Fast

An analysis of one year of City of Edmonton 311 requests (potholes, snow clearing, parking complaints, bylaw issues, and more) to find out **when** demand peaks, **where** it comes from, and **which** requests take longest to resolve.

**Tools:** Python · pandas · SQL (SQLite) · matplotlib · Jupyter
**Data:** [City of Edmonton Open Data, 311 Requests](https://data.edmonton.ca/d/q7ua-agfg)

---

## Key findings

Edmonton's 311 handled **900,530 requests in 2025**.

1. **Demand peaks in early summer.** June was the busiest month (97,172 requests), 1.7x busier than November, the quietest (57,261). May through July alone made up 30% of the year's volume. The request mix shifts with the seasons: snow-on-sidewalk complaints were the #1 request type in January and February, and parking safety complaints were concentrated in May to August (44% of their yearly total).
2. **Downtown generates far more requests than any other neighbourhood, and the reasons differ by area.** Among requests with a neighbourhood recorded, Downtown led with 9,697, about 1.6x the next neighbourhood (Wîhkwêntôwin, 5,988). The top 40 of 407 neighbourhoods produced a third (33%) of all located requests. In central neighbourhoods the most common requests were about parking, untidy properties and encampments. In newer suburbs such as Chappelle, Keswick and The Orchards at Ellerslie, the most common request was a missed garbage pickup.
3. **Safety code and tree requests take the longest to close.** Safety Code Compliance requests had a median of 58.8 days to close, and 1 in 10 took over 222 days. Tree work was the next slowest: Broken Branch had a median of 33.9 days and Pruning 13.9 days. By comparison, Bylaw Complaints, the highest-volume enforcement category (47,546 requests), closed in a median of 8.6 days.

## Charts

![311 requests by month](images/requests_by_month.png)

![Top 15 neighbourhoods](images/top_neighbourhoods.png)

![Median days to close](images/days_to_close.png)

## Approach

**Data.** Pulled every 311 request created in 2025 from the City's SODA API, paging through the results 50,000 rows at a time.

**Cleaning (pandas).** Removed duplicate records, parsed dates and dropped rows with invalid or out-of-year dates, trimmed and standardized text fields, calculated days from request to close, discarded negative durations (closed before opened), and flagged repeat reports that were closed by linking them to an earlier ticket.

\*\*Analysis
