# Nykaa Customer Retention Analysis (Power BI)

**Why aren’t new customers coming back?**

A one-page Power BI dashboard that studies 2,000 new customers acquired between June and August 2026, tracked for repeat orders until 31 October 2026.

## Quick links

- You can access the data from [here](Dataset/).
- You can view the presentation [here](Presentation/Nykaa_PowerBI_Analysis_.pptx).
- You can download the Power BI dashboard file [here](Dashboard/Nykaa_Customer_Retention.pbix).

## Dashboard

![Dashboard](Assets/Dashboard_Screenshot.png)

## Key business questions and insights

![Insights](Assets/Nykaa%20Customer%20Retention%20Insights.png)

## Business problem

Only about 30% of new customers ordered again. The target is 40%, which means roughly 200 more repeat customers. The analysis supports the January–March budget decision: which channel, which welcome offer and which category to push.

| Hypothesis | Question |
|---|---|
| H1 | Do influencer customers come back less than others? |
| H2 | Does the 40% welcome offer attract one-time buyers? |
| H3 | Do skincare buyers come back more than makeup buyers? |

## Dataset

| File | Rows | What it holds |
|---|---|---|
| `Customers.csv` | 2,000 | First order date, city, city tier, age group, channel, welcome offer |
| `Orders.csv` | 3,028 | Order date, customer, product, quantity, discount %, order type |
| `Products.csv` | 29 | Product name, brand, category, MRP |
| `Channels.csv` | 4 | Channel type and June–August spend |

## Workflow

```mermaid
flowchart TD
    A[1. Understand the problem] --> B[2. Import folder]
    B --> C[3. Profile the data]
    C --> D[4. Clean in Power Query]
    D --> E[5. Load and model]
    E --> F[6. DAX measures]
    F --> G[7. Build dashboard]
    G --> H[8. Validate numbers]
    H --> I[9. Insights and actions]
```

### 1. Understand the problem
Define the KPI (repeat rate), the customer group, the time window, the users of the dashboard and the three hypotheses.

### 2. Import the data
`Get Data → Folder → Transform Data`. All four CSV files come from one folder.

### 3. Profile the data
In Power Query, open the **View** tab and turn on:

- **Column quality:** valid, error and empty values.
- **Column distribution:** distinct and unique counts. A primary key has distinct = unique = number of rows.
- **Column profile:** the values inside a selected column, useful for spelling problems.

Set profiling to **the entire dataset** (bottom status bar). By default it checks only the first 1,000 rows.

Inspect for duplicate rows, blank rows, nulls, extra spaces and spelling differences.

### 4. Clean the data (Power Query, M language)

| Step | Where | How |
|---|---|---|
| Promote headers and set data types | All tables | Use first row as headers, then set text, date, number and currency types |
| Check duplicates and blanks | All tables | None found in the source files |
| Standardise city names (`Bombay` → `Mumbai`) | `Customers[City]` | Transform → Replace Values |
| Remove extra spaces (`"Indore "`) | `Customers[City]` | Transform → Format → Trim |
| Convert discount to a percentage (20 → 20%) | `Orders[Discount %]` | Transform → Standard → Divide by 100, then set type to Percentage |

### 5. Load and model
`Close & Apply`, then check the relationships in Model view. All are many-to-one with single-direction filtering.

| Many side | One side | Key |
|---|---|---|
| `Customers` | `Channels` | Acquisition Channel |
| `Orders` | `Customers` | Customer ID |
| `Orders` | `Products` | Product ID |

### 6. Create DAX measures
Power Query uses **M** to prepare data. The report uses **DAX** to create measures, columns and tables. A measure returns a single value for the current filter selection. All measures are kept in the `all_measures` table.

```dax
Sales =
SUMX (
    Orders,
    Orders[Quantity]
        * ( RELATED ( Products[MRP (₹)] )
            - RELATED ( Products[MRP (₹)] ) * Orders[Discount %] )
)

New Customers = COUNT ( Customers[Customer ID] )

Repeat Customers =
CALCULATE (
    DISTINCTCOUNT ( Orders[Customer ID] ),
    Orders[Order Type] = "Repeat Order"
)

Repeat Rate = DIVIDE ( [Repeat Customers], [New Customers], 0 )

CAC = DIVIDE ( SUM ( Channels[Spend Jun-Aug (₹)] ), [New Customers] )

Total orders = COUNT ( Orders[Customer ID] )
```

### 7. Build the dashboard

- **Cards:** Sales, New Customers, Repeat Rate, Repeat Customers, CAC
- **Charts:** orders by channel and order type, repeat rate by welcome offer, orders by category and order type, CAC by channel (use `Channels[Acquisition Channel]` on the axis)
- **Slicers:** City Tier, Brand, Channel Type
- **Design:** custom theme (`Dashboard/Nykaa_Theme.json`) and Nykaa logo

### 8. Validate
Cross-check the card values against the source files, and test each slicer.

## Key results

| KPI | Value |
|---|---|
| Sales (after discount, June–October) | ₹21.8 lakh |
| New customers | 2,000 |
| Repeat customers | 603 |
| Repeat rate | 30.15% (target 40%) |
| Blended CAC | ₹298.7 |

| Channel | Repeat rate | CAC |
|---|---|---|
| Referral | 39.9% | ₹150 |
| Organic | 35.0% | ₹73 |
| Instagram Influencer | 30.6% | ₹424 |
| Google Ads | 21.0% | ₹383 |

| Welcome offer | Repeat rate |
|---|---|
| No offer | 45.6% |
| 20% off | 33.6% |
| 40% off | 15.5% |

| Category of first order | Repeat rate |
|---|---|
| Skincare | 40.4% |
| Haircare | 35.5% |
| Bath & Body | 31.5% |
| Makeup | 22.8% |
| Fragrance | 19.1% |

## Findings

- **H1 not supported.** Influencer customers repeat at 30.6%, close to the average. Google Ads is the weakest channel.
- **H2 supported.** Customers on the 40% offer repeat far less than those on 20% or no offer.
- **H3 supported.** Skincare first-time buyers repeat more than makeup first-time buyers.

These are associations in the data, not proof of cause.

## Recommended actions

1. Test replacing the 40% welcome offer with 20% on part of the new traffic, and compare repeat rate and acquisition volume.
2. Grow the Referral programme, which has the highest repeat rate at a low CAC.
3. Review Google Ads before moving more budget to it.
4. Feature skincare in first-order campaigns.

## Limitations

- Customers acquired in August had less time to reorder than those acquired in June.
- The City Tier and Brand slicers do not filter channel spend, and Brand does not filter New Customers. CAC and Repeat Rate can mislead when those slicers are used.

## Repository structure

```
├── Assets/          Screenshots and logo
├── Dashboard/       .pbix file and theme
├── Dataset/         Four CSV files
├── Presentation/    Case study deck
└── README.md
```

## How to run

1. Open `Dashboard/Nykaa_Customer_Retention.pbix` in Power BI Desktop.
2. To refresh, change the folder path in **Transform Data → Data source settings** to your local `Dataset` folder.

**Tools:** Power BI Desktop, Power Query (M), DAX

**Author:** Ayush Kurhade