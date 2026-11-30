> **Part 3 of 3** in the Menu Performance Analysis for 2027 Store Planning. See also: [Part 1: Excel Menu Performance Analysis](https://github.com/joserodrigodiga/excel-menu-performance-analysis) | [Part 2: SQL Menu Questions](https://github.com/joserodrigodiga/sql-menu-questions)

# Data Studio Menu Performance Interactive Dashboard

**Question:** Which items should be added to the 2027 new store menu?

**Live dashboard:** [Open in Data Studio](https://datastudio.google.com/reporting/8b15dddf-5e66-4042-a7f2-39c6092fd092)

**Data note:** Figures are scaled to protect the owner's financial information. Rankings, trends and shares reflect the real patterns.

## Tools
Data Studio (formerly Looker Studio), Google Sheets

## What's in the dashboard
- **Scorecards:** total sales, average daily sales, units sold, top item share, growth rate, zero-sale days %
- **Charts:** average daily units by item, monthly total sales, category share by total sales, average sales per open day by weekday
- **Ranking table:** candidates highlighted
- **Filters:** date range, category and item

## Screenshots
**Dashboard overview**![Dashboard overview](menu-dashboard-overview.png)
**Filtered view**![Filtered view](menu-dashboard-filtered.png)

## Key findings
- Candidates: S2, S4, RT1, RT4, and RT5 rank highest in their groups on daily units, trend, and consistency.
- S4 sells the most per day, followed by RT5 and S2.
- Sandwich-Combo is the largest category at 39% of revenue.
- Revenue peaked in Jan and Jul 2026, and recent sales per open day are up 35.7%.

## How it was built
- Converted the Excel workbook to Google Sheets
- Connected Cleaned Data, Calendar, Summary, Ranking, Category, and Weekday.
- Pasted formulas as values where conversion broke them.

## Limitations
- No cost data: Items were ranked by sales performance, not pprofit.
- Data period: Sales end Sep 30, 2026. Items were compared from Sep 1, 2025, when all 9 were on the menu.
- Shorter rice topper history: Rice toppers launched in September 2025, so they have less history than sandwiches. Their early trend may include launch ramp-up.
- Store operations: Sundays and owner-confirmed closures were excluded. Days with no recorded sales were counted as open days with zero sales.
- Franchise influence: Sales of the franchised brand may affect these items' sales (for example, add-on purchases). This could not be measured.
- Candidates, not final decisions: Results are candidates for the 2027 menu, pending margin review, owner feedback, prep time, and ingredient availability.
- Figures are scaled to protect business data.

## Files
- `menu-dashboard-overview.png`, `menu-dashboard-filtered.png`: screenshots
