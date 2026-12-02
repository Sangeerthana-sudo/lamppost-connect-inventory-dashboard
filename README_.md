# LampPost Connect Al Ain: Inventory & Campaign Dashboard (Power BI)

**Level:** Advanced · **Tools:** Power BI Desktop, Power Query (M), DAX

An inventory and campaign dashboard for an outdoor advertising platform in Al Ain. It tracks month-end site occupancy, revenue by zone and advertiser, and QR scan performance by site format, with a what-if rate increase.

> **Data note:** The data is synthetic practice data generated for learning. It is not real company data.

![Dashboard](https://github.com/Sangeerthana-sudo/lamppost-connect-inventory-dashboard/blob/main/Lampost_ss1.png)(https://github.com/Sangeerthana-sudo/lamppost-connect-inventory-dashboard/blob/main/Lamppost_ss2.png)(https://github.com/Sangeerthana-sudo/lamppost-connect-inventory-dashboard/blob/main/Lamppost_ss3.png)

## Business questions
1. What share of the 60 sites is booked at each month end?
2. Which zones and advertisers bring the most revenue?
3. Which site format (Lamp Post Banner, Unipole, Bridge Banner) gets the best QR scan rate?
4. What happens to revenue if rates rise by 10%?

## Key results
| KPI | Value |
|-----|-------|
| Booking revenue | about 13.04M AED |
| Bookings | 700 |
| Average occupancy | about 76% (peak near 92% in Nov 2025) |
| Impressions | about 203.3M |
| QR scan rate | about 0.65% |

## Dataset (`data/`)
| File | Rows | Columns |
|------|------|---------|
| p3_bookings.csv | 700 | BookingID, SiteID, AdvertiserID, StartDate, EndDate, Months, DiscountPct, Revenue_AED |
| p3_sites.csv | 60 | SiteID, Zone, Format, Faces, MonthlyRate_AED, DailyTraffic |
| p3_advertisers.csv | 12 | AdvertiserID, Advertiser, Industry |
| p3_campaign_results.csv | 400 | BookingID, Impressions, QRScans, Enquiries, Rating_1to5 (400 of the 700 bookings) |

## Method
1. **Query parameter** `FolderPath` and a blank query per file, so the data folder can change in one place.
2. **Clean:** set types, remove duplicate IDs, check column quality.
3. **Date table** from Jan 2025 to Sep 2026, marked as date table.
4. **Model:** Sites and Advertisers to Bookings (one-to-many); Bookings to CampaignResults (one-to-one, single direction); Date to Bookings[StartDate].
5. **Measures (selection):**
```
Revenue = SUM(Bookings[Revenue_AED])
QR Scan Rate = DIVIDE(SUM(CampaignResults[QRScans]), SUM(CampaignResults[Impressions]))

Active Sites =
VAR d = MAX('Date'[Date])
RETURN CALCULATE(DISTINCTCOUNT(Bookings[SiteID]), REMOVEFILTERS('Date'),
    FILTER(Bookings, Bookings[StartDate] <= d && Bookings[EndDate] >= d))

Occupancy % = DIVIDE([Active Sites], DISTINCTCOUNT(Sites[SiteID]))
Avg Occupancy % = AVERAGEX(VALUES('Date'[YearMonth]), [Occupancy %])
Revenue YTD = TOTALYTD([Revenue], 'Date'[Date])
Projected Revenue = [Revenue] * (1 + 'Rate Uplift %'[Rate Uplift % Value] / 100)
```
6. **What-if parameter** "Rate Uplift %" (0 to 30%) driving Projected Revenue.
7. **Visuals:** 5 KPI cards, occupancy line, revenue by zone, QR scan rate by format, top 6 advertisers; a **drill-through page** (Zone Detail) and a **tooltip page**.

## Skills demonstrated
Query parameters · month-end occupancy DAX · time intelligence · one-to-one relationships · what-if parameters · drill-through · custom tooltips

## How to open
1. Install [Power BI Desktop](https://github.com/Sangeerthana-sudo/lamppost-connect-inventory-dashboard/blob/main/Lamppost_Dashboard.pbix) (free, Windows).
2. Open `Project3_LampPost.pbix`.
3. Change the `FolderPath` parameter (Home > Transform data > Edit parameters) to the `data/` folder on your computer.

## Repository structure
```
├── README.md
├── Project3_LampPost.pbix
├── images/dashboard.png
└── data/
```

## Author
Sangeerthana P · LinkedIn: linkedin.com/in/sangeerthana-parayi-834917243
