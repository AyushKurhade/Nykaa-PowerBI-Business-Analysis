# Nykaa Customer Retention Analysis | Power BI

**Why aren’t new customers coming back?**

An end-to-end Power BI business analysis of 2,000 new Nykaa customers acquired between June and August 2026, tracked for repeat purchases until 31 October 2026.

The project investigates customer retention across acquisition channels, welcome offers, and product categories to support better marketing budget allocation.

---

## Dashboard Preview

![Nykaa Customer Retention Dashboard](Assets/Dashboard_Screenshot.png)

## Project Resources

Explore the complete project files and supporting resources:

| Resource | Description | Access |
|---|---|---|
| Dataset | Four source CSV files used for analysis | [View Dataset](Dataset/) |
| Presentation | Complete project case study and findings | [View Presentation](Presentation/) |
| Power BI Dashboard | Interactive Power BI report and custom theme | [View Dashboard](Dashboard/) |
| Assets | Dashboard screenshots, insights graphic and logo | [View Assets](Assets/) |

---

## Business Problem

Only approximately 30% of newly acquired customers placed a repeat order, against a business target of 40%.

This represents a gap of approximately 200 additional repeat customers.

The objective is to identify customer retention patterns and determine where Nykaa should allocate its January–March acquisition budget.

### Business Hypotheses

| Hypothesis | Business Question |
|---|---|
| H1 | Do customers acquired through influencer marketing have lower repeat rates? |
| H2 | Does the 40% welcome offer attract more one-time buyers? |
| H3 | Do skincare customers return more frequently than makeup customers? |

## Dataset Overview

Four CSV files were used for the analysis.

| File | Rows | Description |
|---|---:|---|
| `Customers.csv` | 2,000 | Customer details, acquisition date, city, age group, channel and welcome offer |
| `Orders.csv` | 3,028 | Order transactions, dates, products, quantities, discounts and order types |
| `Products.csv` | 29 | Product names, brands, categories and MRP |
| `Channels.csv` | 4 | Acquisition channels and advertising expenditure |

## Project Workflow

```mermaid
flowchart TD
    A["1. Understand Business Problem"] --> B["2. Import CSV Files (Folder)"]
    B --> C["3. Data Profiling"]
    C --> D["4. Data Cleaning (Power Query)"]
    D --> E["5. Data Modeling"]
    E --> F["6. DAX Measures"]
    F --> G["7. Dashboard Development"]
    G --> H["8. Validation"]
    H --> I["9. Business Insights and Recommendations"]
```

### 1. Understand the Business Problem

Defined repeat rate as the primary KPI, identified the customer acquisition period, established the observation window and formulated three business hypotheses.

### 2. Import the Data

Imported all four CSV files using:

`Get Data → Folder → Transform Data`

### 3. Data Profiling

Used Power Query's data profiling features:

- **Column Quality:** Identified valid, error and empty values.
- **Column Distribution:** Examined distinct and unique values.
- **Column Profile:** Inspected individual column values and potential inconsistencies.

Changed profiling from the default first 1,000 rows to the entire dataset.

Also inspected duplicate records, null values, extra spaces and spelling inconsistencies.

### 4. Data Cleaning – Power Query

| Transformation | Table / Column | Action |
|---|---|---|
| Promote headers | All tables | Used first row as headers |
| Data types | All tables | Assigned appropriate text, date and numeric types |
| City standardisation | `Customers[City]` | Replaced Bombay with Mumbai |
| Remove extra spaces | `Customers[City]` | Applied Trim transformation |
| Discount conversion | `Orders[Discount %]` | Divided values by 100 and converted to percentage |

No duplicate or blank records were found in the source files.

### 5. Data Modeling

Established relationships between the four tables using many-to-one relationships with single-direction filtering.

| Many Side | One Side | Relationship Key |
|---|---|---|
| Customers | Channels | Acquisition Channel |
| Orders | Customers | Customer ID |
| Orders | Products | Product ID |

**Data Model:**

`Channels → Customers → Orders ← Products`

### 6. DAX Measures

Power Query (M) was used for data preparation, while DAX was used for calculations and business KPIs.

Created a dedicated `all_measures` table to organise the measures.

**Key DAX Measures**

```dax
Sales =
SUMX (
    Orders,
    Orders[Quantity]
        * (
            RELATED ( Products[MRP (₹)] )
            - RELATED ( Products[MRP (₹)] ) * Orders[Discount %]
        )
)

New Customers =
COUNT ( Customers[Customer ID] )

Repeat Customers =
CALCULATE (
    DISTINCTCOUNT ( Orders[Customer ID] ),
    Orders[Order Type] = "Repeat Order"
)

Repeat Rate =
DIVIDE ( [Repeat Customers], [New Customers], 0 )

CAC =
DIVIDE (
    SUM ( Channels[Spend Jun-Aug (₹)] ),
    [New Customers]
)

Total orders =
COUNT ( Orders[Customer ID] )
```

### 7. Dashboard Development

Developed a one-page interactive Power BI dashboard.

**KPI Cards**
- Sales
- New Customers
- Repeat Rate
- Repeat Customers
- Customer Acquisition Cost (CAC)

**Visualisations**
- Orders by acquisition channel and order type
- Repeat rate by welcome offer
- Orders by product category and order type
- CAC by acquisition channel

**Interactive Slicers**
- City Tier
- Brand
- Channel Type

Also implemented a custom Power BI theme and Nykaa branding.

### 8. Dashboard Validation

Cross-checked KPI calculations against the source data and tested dashboard interactions and slicers.

---

## Key Business Results

### Overall Performance

| KPI | Result |
|---|---:|
| Sales (June–October 2026) | ₹21.8 Lakh |
| New Customers | 2,000 |
| Repeat Customers | 603 |
| Repeat Rate | 30.15% |
| Business Target | 40% |
| Blended CAC | ₹298.70 |

### Acquisition Channel Analysis

| Channel | Repeat Rate | CAC |
|---|---:|---:|
| Referral | 39.9% | ₹150 |
| Organic | 35.0% | ₹73 |
| Instagram Influencer | 30.6% | ₹424 |
| Google Ads | 21.0% | ₹383 |

### Welcome Offer Analysis

| Welcome Offer | Repeat Rate |
|---|---:|
| No Offer | 45.6% |
| 20% Off | 33.6% |
| 40% Off | 15.5% |

### Product Category Analysis

| First Order Category | Repeat Rate |
|---|---:|
| Skincare | 40.4% |
| Haircare | 35.5% |
| Bath & Body | 31.5% |
| Makeup | 22.8% |
| Fragrance | 19.1% |

---

## Key Findings

![Nykaa Customer Retention Insights](Assets/Nykaa%20Customer%20Retention%20Insights.png)

**H1 – Influencer Acquisition Hypothesis Not Supported**

Influencer customers recorded a 30.6% repeat rate, close to the overall average. Google Ads showed the weakest retention at 21%.

**H2 – Welcome Offer Hypothesis Supported**

Customers receiving a 40% discount had a 15.5% repeat rate, compared with 33.6% for 20% off and 45.6% for no offer.

**H3 – Product Category Hypothesis Supported**

Skincare customers recorded the highest repeat rate at 40.4%, while makeup customers recorded 22.8%.

*These findings represent associations in the available dataset and do not establish causation.*

## Business Recommendations

1. **Review Welcome Offers:** Test replacing the 40% discount with a 20% offer for a portion of new customers and compare retention and acquisition volume.
2. **Expand Referral Marketing:** Invest further in referrals, which show the highest repeat rate alongside relatively low CAC.
3. **Review Google Ads:** Evaluate campaign performance before allocating additional acquisition budget.
4. **Promote Skincare:** Prioritise skincare in first-order campaigns based on its stronger repeat purchase performance.

## Limitations

- Customers acquired in August had a shorter observation period than customers acquired in June.
- City Tier and Brand slicers do not filter channel advertising spend.
- The Brand slicer does not filter New Customers.
- Consequently, CAC and Repeat Rate may be misleading under certain slicer selections.

## Repository Structure

```text
Nykaa-Power-BI-Analysis/
│
├── Assets/
│   ├── Dashboard_Screenshot.png
│   ├── Nykaa Customer Retention Insights.png
│   └── Nykaa_Logo.png
│
├── Dashboard/
│   ├── Nykaa_Customer_Retention.pbix
│   └── Nykaa_Theme.json
│
├── Dataset/
│   ├── Customers.csv
│   ├── Orders.csv
│   ├── Products.csv
│   └── Channels.csv
│
├── Presentation/
│   └── Nykaa_PowerBI_Analysis_.pptx
│
└── README.md
```

## How to Run the Project

1. Clone or download this repository.
2. Open `Dashboard/Nykaa_Customer_Retention.pbix` using Power BI Desktop.
3. To refresh the dataset, navigate to **Transform Data → Data Source Settings**.
4. Update the folder path to your local `Dataset` directory.
5. Apply changes and explore the interactive dashboard.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query (M)
- DAX
- Data Cleaning & Transformation
- Data Modeling
- Business Intelligence
- Customer Retention Analysis

---

## 👨‍💻 Author

**Ayush Satishrao Kurhade**

- 🔗 GitHub: [AyushKurhade](https://github.com/AyushKurhade)
- 💼 LinkedIn: [ayushk30](https://www.linkedin.com/in/ayushk30/)
