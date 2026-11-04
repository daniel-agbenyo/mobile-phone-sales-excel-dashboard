# 📱 Mobile Phone Sales Analysis — Excel Dashboard

**Velocity Phone Inc. · 2024 Sales Performance · The Data Immersed (TDI) Sapphire Cohort Capstone**

An end-to-end Excel analytics project: cleaning a year of transaction data, building pivot-driven analysis, and delivering an interactive dashboard with business recommendations for a multi-country mobile phone retailer in Asia.

![Dashboard preview](images/dashboard.png)

---

## 📌 Business Problem

Velocity Phone Inc. sells smartphones across **India, Turkey, Bangladesh and Pakistan** and wanted clearer insight into sales performance, customer behaviour and product trends to improve inventory planning, marketing and market expansion.

As the Data Analyst Intern, my brief was to turn raw 2024 transaction records into a dashboard that shows where the business is winning, where it is falling short, and what to do about it.

**Key challenges the data revealed:**
1. Monthly revenue drops sharply in **September** (and April).
2. **Pakistan** generates far less volume and revenue than India and Bangladesh.
3. **Xiaomi** trails every other brand on revenue.

---

## 🗂️ Dataset

| | |
|---|---|
| **Source** | Velocity Phone Inc. sales records (provided by TDI) |
| **Period** | January – December 2024 |
| **Records** | 366 transactions, 20 fields |
| **Coverage** | 5 brands (Apple, Samsung, OnePlus, Google, Xiaomi) · 19 models · 4 countries · 25 cities |

**Fields:** Transaction ID, Transaction Date, End of Month, Mobile Model, Brand, Storage Size, Color, Operating System, Price, Units Sold, Total Revenue *(derived)*, Sales Channel, Payment Type, Customer Age, Customer Age Group, Customer Gender, Country, City, Latitude, Longitude.

A full **Data Dictionary** sheet is included in the workbook.

---

## 🧹 Data Cleaning & Transformation

- Checked for duplicate records: none found
- Removed extra spaces with `TRIM()`
- Checked for blank cells: none found
- Standardised column names (removed underscores, e.g. `Units_Sold` → `Units Sold`)
- Validated data types for each column (dates, currency, numbers, text)
- **Derived column:** `Total Revenue = Price × Units Sold`
- Converted the cleaned range into a structured Excel Table (`Sales_Table`) to feed all pivots

---

## 📊 Dashboard & Analysis

The workbook has four sheets:

| Sheet | Contents |
|---|---|
| **Dashboard** | KPI cards, interactive charts and a month slicer |
| **Pivot Table** | 15 pivot tables behind every visual |
| **Sales_Table** | Cleaned, enriched data table |
| **Data Dictionary** | Field definitions |

**KPI cards:** Total Transactions (366) · Units Sold (18,548) · Median Customer Age (38)

**Visuals (each one answers a specific question):**
- Total Monthly Revenue and Total Monthly Sales: *how does demand move through the year?*
- Best-selling Mobile Models in each Month, filtered by slicer: *which products drive each month?*
- Total Revenue per Brand: *which brands carry the business?*
- Revenue Performance by Country: *which markets matter most?*
- Most Popular Brand in each Country
- Payment Channel Revenue Distribution and Payment Types by Sales Channel: *how do channel and payment method relate to revenue?*
- Most Used Payment Type / Channel of Payment in each Country

**Interactivity:** the month slicer lets users filter the visuals to explore any month of the year.

---

## 💡 Key Insights

**Total revenue: ~$14.5M**

- **Markets:** India is the largest market at **$6.97M (48%)** from 169 transactions, followed by Turkey at **$5.42M (37%)**. Pakistan brought in only **$382K from 10 transactions**, with no sales at all in six months of the year.
- **Brands:** Apple leads revenue at **$3.64M (25%)** from just 83 transactions, which shows how much premium pricing contributes. Xiaomi is lowest at **$1.82M (12.5%)**, with an average price of $490.
- **Products:** Samsung Z Fold 6 (**$1.68M**), Galaxy S25 Ultra (**$1.28M**) and Pixel 9 Pro (**$1.27M**) are the top-grossing models. Premium devices out-earn mid-range ones despite lower unit volume.
- **Seasonality:** Monthly revenue follows a "W" shape. January is the peak (**$1.41M**), and September (**$988K**) and April (**$1.04M**) are the lowest months. Q1 is the strongest quarter and Q2 the weakest.
- **Channels:** Online drives **62%** of revenue ($9.05M), Retail Stores 26%, and Partner only 12% ($1.75M).
- **Payments:** EMI (**$3.89M**) and Credit Card (**$3.84M**) together account for **53%** of revenue. Customers are financing their high-value purchases.
- **Customers:** Female customers generate **$7.2M vs $6.1M** for male customers. The 26–33 and 42–49 age groups together contribute **~42%** of revenue.

---

## ✅ Recommendations

1. **Focus on India's online channel.** Increase digital ad spend and promotions, especially in Q2 when India's revenue dips.
2. **Lead premium sales with EMI.** Pair flagship devices with instalment offers in India and Turkey to reduce price friction.
3. **Run flagship campaigns in India and Turkey.** Apple and Samsung dominate both markets, so new launches should start there.
4. **Target women aged 26–41.** This is the highest-revenue customer segment and an under-targeted one.
5. **Plan inventory around the seasonal curve.** Stock up ahead of January and Q4, and keep inventory lean in April and September.
6. **Expand in Pakistan.** The low sales point to minimal market presence rather than a lack of demand. A distributor or retail partnership, particularly for OnePlus (zero presence) and Apple, could unlock growth.
7. **Fix or reallocate the Partner channel.** It has the lowest revenue per transaction, so either renegotiate deal terms or shift that budget to Online and Retail.

---

## 📁 Repository Structure

```
├── Mobile Phone Sales Analysis/
│   ├── Mobile Phone Sales Dataset.xlsx      # Final workbook: cleaned data, pivots, dashboard
│   ├── Mobile Phone Sales Dataset copy.xlsx # Original raw dataset
│   ├── Mobile Phone Sales Report.docx       # Full project report
│   └── Mobile Phone Sales Powerpoint.ppt    # Executive summary presentation
├── Mobile_Phone_Sales_Report_Final.docx     # Final insights & recommendations write-up
├── images/
│   └── dashboard.png                        # Dashboard screenshot
└── README.md
```

---

## 🛠️ Tools & Skills

**Microsoft Excel:** Excel Tables, Pivot Tables, Pivot Charts, Slicers, KPI cards, `TRIM()`, calculated columns, data validation, dashboard design
**Skills:** data cleaning, exploratory analysis, data visualisation, business storytelling, strategic recommendations

---

## ▶️ How to Use

1. Download `Mobile Phone Sales Analysis/Mobile Phone Sales Dataset.xlsx`.
2. Open it in **Microsoft Excel 2016 or later** (slicers and pivot charts need desktop Excel for full interactivity).
3. Go to the **Dashboard** sheet and use the **Months slicer** to filter the visuals.
4. See the **Pivot Table** sheet for the calculations behind each chart.

---

## 👤 Author

**Daniel Agbenyo**, Data Analyst
📍 Accra, Ghana · [LinkedIn](https://linkedin.com/in/daniel-agbenyo)

*Capstone project completed as part of The Data Immersed (TDI) Sapphire Cohort.*
