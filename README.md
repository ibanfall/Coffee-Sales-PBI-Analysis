# Coffee Sales Analysis

## Background and Overview

Between March 2024 and March 2025, a recently opened coffee business recorded transactions across eight drink products, in different days of the week, and in different times of day. Using these transaction records, this analysis goes beyond total sales to examine which products drive orders and revenue, when customers buy throughout the day and week, and how demand can guide inventory and staffing decisions.

To help create data-informed decisions, insights and recommendations are provided on the following areas:
- **Sales Performance**: Evaluation of daily sales patterns, weekday vs. weekend share, and month-over-month movement.
- **Product Performance**: Focused on the products contributing most to orders and revenue, and how they differ in price and average order value.
- **Demand and Inventory Planning**: Examination of order demand by hour and day of the week, and which products sell at which time of day, to help managers and staff plan stock levels, preparation, and staffing.

The Kaggle dataset can be found [here](https://www.kaggle.com/datasets/navjotkaushal/coffee-sales-dataset)  
You can view the dashboard screenshots in the [Dashboard Preview](#dashboard-preview) section below.  
You can download the Power BI file [here](docs/Coffee_Dashboard.pbix?raw=true)

<br/>

## Dashboard Preview

### Home Page
<img width="1311" height="732" alt="image" src="https://github.com/user-attachments/assets/f9489389-e888-464e-a689-5a2c17eefdd9" />


### Products Page
<img width="1301" height="732" alt="image" src="https://github.com/user-attachments/assets/8452af0a-b6ef-4562-a11c-84f26139d8d0" />

### Details Page
<img width="1305" height="735" alt="image" src="https://github.com/user-attachments/assets/d2b87d4f-39b3-4350-8772-84bfad050dad" />

<br/>

## Data Structure Overview

The dataset contains transaction-level coffee shop sales records with information about the drink sold, payment type, amount paid, and the date and time of each purchase.

Each record represents one sale. The dataset contains **3,547 records** covering **March 2024 to March 2025**.

### Key Data Fields

| Field | Description |
|---|---|
| `Date` | Date of the transaction (YYYY-MM-DD) |
| `Time` | Exact time of the transaction (HH:MM:SS) |
| `hour_of_day` | Hour of purchase (0-23) |
| `Time_of_Day` | Categorized time of purchase: Morning, Afternoon, or Night |
| `Weekday` | Day of the week (Mon, Tue, ...) |
| `Weekdaysort` | Numeric weekday order (1 = Mon, 7 = Sun), used for sorting |
| `Month_name` | Month of purchase (Jan, Feb, ...) |
| `Monthsort` | Numeric month order (1 = Jan, 12 = Dec), used for sorting |
| `cash_type` | Payment type (cash or card) |
| `money` | Transaction amount, used as the sales metric in this analysis |
| `coffee_name` | Drink sold in the transaction |  

The data was modeled in Power BI as a star schema before analysis. See [Appendix: Data Preparation](#appendix-data-preparation) for the data model and table structure.

<br/>

## Executive Summary

The business generated approximately **$112.25K in sales** from **3.55K orders** between March 2024 and March 2025, with an average order value of **$31.65**. The latest month grew **9.77%** in sales and **9.88%** in orders versus the prior month, while average order value was nearly flat (**-0.11%**).

- **Products:** Sales are concentrated in a few drinks. **Latte** is the revenue leader at **23.94%** of sales, followed by **Americano with Milk (22.05%)** and **Cappuccino (15.54%)**, which together make up about **61.5%** of sales. **Americano with Milk** is the best seller by volume at **22.81%** of orders. **Espresso** is the smallest at **3.64%** of orders and **2.40%** of sales.
- **Pricing:** Current prices range from **$21.06 (Espresso)** to **$35.76 (Latte, Cappuccino, Cocoa, Hot Chocolate)**. Order volume and sales rank differently, because higher-priced drinks earn more per order (for example, Cappuccino ranks 4th in orders but 3rd in sales).
- **Weekday vs. weekend:** Weekdays generate **74.99% ($84.18K)** of sales and weekends **25.01% ($28.07K)**. Monday and Tuesday are the busiest days (**544** and **572** orders) and Sunday is the slowest (**419**).
- **Time of day:** Orders are spread almost evenly across the day: Afternoon (**33.97%**), Morning (**33.3%**), and Night (**32.73%**). Product preference changes through the day, with Americano-based drinks leading in the morning and milk-based and chocolate drinks gaining share at night.
- **Trend:** Weekly orders rose after both price reductions (4/20 and 7/6/2024) and peaked at about 100 per week in early 2025. The 9/28/2024 change partly reversed the cuts, so the current price sits between the last two periods (e.g., Americano with Milk: $32.82 → $27.92 → **$30.86**). Lower prices coincide with higher demand, though seasonality may also play a part.

<br/>

## Summary of Insights

### Sales Performance
- **Overall performance:** Total sales reached **$112.25K** across **3.55K orders** at an average order value of **$31.65**. Latest-month sales were up **9.77%** and orders up **9.88%**, while average order value dipped slightly (**-0.11%**), suggesting growth is driven by order volume rather than larger tickets.

- **Daily sales trend:** Daily sales are typically around **$3.5K–$4.5K** against a monthly average of roughly **$3.6K**, with the strongest days (for example, the 3rd, 5th, 11th, 14th, 17th, 20th, and 21st) reaching about **$4.5K**. Days 29-31 tend to be lower, with the 31st the lowest at roughly **$2.3K**, because these dates do not occur in every month.

- **Weekday vs. weekend:** Weekends average **8.16 orders per day** versus **9.77** on weekdays, about **17% fewer**, and average daily sales follow the same gap (**$257.52** vs. **$309.47**). Average order value is nearly identical (**$31.57** vs. **$31.67**), so the weekend gap comes from fewer orders, not smaller tickets. Sunday is the weakest day (**7.76** orders, **$246.96**) and Tuesday the strongest (**10.40** orders, **$330.33**).

### Product Performance
- **Orders:** The top 3 are **Americano with Milk** (**809 orders**, **22.81%** of orders), **Latte** (**757 orders**, **21.34%** of orders), and **Americano** (**564 orders**, **15.90%** of orders), together **60.05%** of orders. The bottom 2 are **Cocoa** (**239 orders**, **6.74%** of orders) and **Espresso** (**129 orders**, **3.64%** of orders), together **10.38%** of orders, with Espresso having **110 fewer orders** than Cocoa.

- **Sales:** The top 3 are **Latte** (**$26,875**, **23.94%** of sales), **Americano with Milk** (**$24,751**, **22.05%** of sales), and **Cappuccino** (**$17,439**, **15.54%** of sales), together **61.53%** of sales. The bottom 2 are **Cortado** (**$7,385**, **6.58%** of sales) and **Espresso** (**$2,690**, **2.40%** of sales), together **8.98%** of sales, with Espresso earning about **$4.7K less** than Cortado.

- **Price effect:** Price is why the order and sales rankings differ.
  - **Latte vs. Americano with Milk:** Americano with Milk leads in orders (**809 vs. 757**, **52 more orders**), but Latte leads in sales (**$26.9K vs. $24.8K**, about **$2.1K more**). Latte is priced at **$35.76** versus **$30.86**, a difference of **$4.90** per drink, which explains its lead at sales.
  - **Cappuccino vs. Americano:** Americano is 3rd in orders (**564 vs. 486**, **78 more orders**), but Cappuccino is 3rd in sales (**$17.4K vs. $14.7K**, about **$2.8K more**). Cappuccino is priced at **$35.76** versus **$25.96**, a difference of **$9.80** per drink.
  - **Hot Chocolate and Cocoa vs. Cortado:** Cortado is 5th in orders (**287**) but 7th in sales (**$7.4K**). Hot Chocolate has **11 fewer orders** (**276**) but earns about **$2.5K more** (**$9.9K**), and Cocoa has **48 fewer orders** (**239**) but earns about **$1.1K more** (**$8.5K**). Both are priced at **$35.76** versus Cortado's **$25.96**, a difference of **$9.80** per drink.
  - **Espresso:** At **$21.06**, the cheapest drink (**$4.90** below Americano and Cortado), it is lowest in both orders and sales, so a low price alone has not driven volume.
 
- **Peak time by product:** The top performers sell at different times of the day, so demand is spread across the day. The top 3 drinks by share of orders in each period are:
  - **Morning (6 AM – 11 AM):** **Americano with Milk** (**28.03%**), Americano (**18.54%**), and Latte (**18.20%**). Americano with Milk, the top seller in orders, peaks here.
  - **Afternoon (12 PM – 4 PM):** **Latte** (**22.41%**), Americano with Milk (**19.83%**), and Americano (**19.34%**). Americano, 3rd in orders, peaks here.
  - **Night (5 PM – 10 PM):** **Latte** (**23.43%**), Americano with Milk (**20.59%**), and Cappuccino (**17.23%**). Latte the top in sales, peaks here.

### Time-of-Day and Day-of-Week Demand
- **Peak hours:** The dashboard flags **Afternoon (12 PM–4 PM)** as the peak day part, but the margin is small: Afternoon holds **33.97%** of orders (**1,205**), Morning **33.3%** (**1,181**), and Night **32.73%** (**1,161**). By hour, **10 AM** is the single busiest at **328 orders** (**$10.2K**, best seller Americano with Milk), followed by **11 AM** (**283**) and **4 PM** (**278**). The quietest hours are **6 AM** (**5 orders**), **10 PM** (**113**), and **7 AM** (**88**). Demand is spread across the day rather than concentrated in one window.

- **Day of week:** **Tuesday** is the busiest day, with **572 orders** (**10.40 orders per day**), and **Sunday** is the slowest, with **419 orders** (**7.76 orders per day**), about **25% fewer** per day. **Americano with Milk** is the best seller on both, and on four of the seven days overall (Tue, Wed, Sat, and Sun). Latte leads on Monday, Thursday, and Friday.

### Pricing
- **Price changes:** The price changes appear to be company-wide, with new prices rolled out in four periods: **Mar 1 – Apr 19**, **Apr 20 – Jul 5**, **Jul 6 – Sep 27**, and **Sep 28 – Mar 23**. The dates marked on the weekly orders chart (**4/20/2024**, **7/6/2024**, and **9/28/2024**) are the most common start dates found across products. Individual products did not all change on exactly these dates, and some started charging the new price a little after the period began.

<br/>
<br/>

## Recommendations

Based on the findings and insights from this analysis, the following recommendations outline potential opportunities for improving menu, pricing, and staffing decisions:

| Priority | Recommendation | Supporting Insight | Suggested Action | Related Team |
|---|---|---|---|---|
| **High** | **Protect availability and quality of the top three drinks** | Latte, Americano with Milk, and Cappuccino generate about **61.5%** of sales. | Make sure ingredients (milk, espresso supply) and staffing cover these drinks first, especially in the time windows where each one peaks. | Operations |
| **High** | **Evaluate the impact of the 9/28/2024 price change** | Weekly orders rose in early 2025 after the latest price change, and average order value stayed flat (**-0.11%**). | Compare orders and sales before and after each price change while controlling for season, and confirm whether prices can be held or raised. | Finance |
| **Medium** | **Pilot a weekend promotion** | Weekends produce **25.01%** of sales, and Sunday is the slowest day (**419** orders vs. **572** on Tuesday). | Test a weekend offer (e.g., a bundle or loyalty reward) for several weeks and compare Saturday and Sunday orders against the baseline. | Marketing |
| **Medium** | **Review the Espresso offering** | Espresso is the lowest-priced drink ($21.06) and the lowest seller (**3.64%** of orders, **2.40%** of sales). | Test bundling it with a pastry or a morning combo, or review whether it should remain on the menu. | Operations |
| **Low** | **Test a night-time hot drink promotion** | Hot Chocolate, Cocoa, Cappuccino, and Latte all peak at night, and Hot Chocolate share is highest then (**12.66%**). | Run a limited evening offer on these drinks and monitor order volume and average order value. | Marketing |

<br/>

## Limitations and Caveats

- **No cost or profit data:** The dataset has no ingredient cost, margin, or labor data. Findings describe sales and order volume only, and cannot establish profitability or the best price point.
- **Limited time window:** The data covers about 13 months, so March is the only month seen in both years. Seasonality and year-over-year growth cannot be confirmed.
- **No customer or location detail:** Card identifiers are anonymized, and no store location or customer attributes are included, so loyalty, repeat purchase behavior, and location differences cannot be analyzed.


<br/>

## Appendix: Data Preparation

The data was loaded into Power BI and modeled as a star schema with one fact table and three dimension tables.

### Data Model

| Table | Type | Created In | Main Columns |
|---|---|---|---|
| `Fact_Sales` | Fact | Power Query | `TransactionID`, `Date`, `HourKey`, `ProductName`, `SalesAmount` |
| `Dim_Date` | Dimension | DAX calculated table | `Date`, `DayType`, `MonthName`, `MonthNumber`, `WeekdayName`, `WeekdayNumber`, `WeekStart`, `Year`, `YearMonth` |
| `Dim_Hour` | Dimension | Power Query | `HourKey`, `HourLabel`, `TimeOfDay`, `TimeOfDaySort` |
| `Dim_Product` | Dimension | Power Query | `ProductKey`, `ProductName` |

<img width="945" height="612" alt="image" src="https://github.com/user-attachments/assets/3e3d5101-6e3b-44dc-adf0-b77e261fad5d" />

