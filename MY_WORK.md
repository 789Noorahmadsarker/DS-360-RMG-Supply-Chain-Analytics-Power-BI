# My Work and Solution

[← Back to project introduction](README.md) · [← Problem statement](PROBLEM_STATEMENT.md)

---

## Summary

I built a Power BI report with a home page, a guide page and four sections. It follows every order from three angles: was it complete, was it on time, and how much was missing.

**Tools:** Power BI Desktop · Power Query · DAX · Data Modeling · Microsoft PowerPoint

**🔗 Live dashboard:** [Open the interactive report](https://app.powerbi.com/view?r=eyJrIjoiOThmM2Y1YjUtMTZmZC00YTNiLWI2ZTEtMzFkNDVhOWQxYzE3IiwidCI6Ijk4YzlhMDgxLWUzYjktNGM2ZS05ZDJiLTVkNDcyNTE2YzBlYSIsImMiOjEwfQ%3D%3D)<br>
<sub>Tip: use Ctrl + click (Cmd + click on Mac) to open it in a new tab.</sub>

---

## 1. Data Model and Calculations

- Brought order, delivery, buyer, city and product data into **one data model**.
- Built measures at **three levels**: orders, order lines and units. An order passes only when all of its lines pass.
- Built a **comparison filter** that sets the selected year against the same period one week, month, quarter or year earlier.
- Built **fill rate targets** that stay fixed while the filters change, with the gap to target and the number of days above it.
- Set the quarters to match the six working months: Q1 is March to May, and Q2 is June to August.

## 2. Design and Navigation

- One navy, light blue and orange design on every page, at 880 × 675 px.
- A **home page** with a button to each section, and a Home button on every page.
- An **"About This Report" page** that explains the data, the pages and the key terms with worked examples.
- **Tabs** inside each section, and buttons that switch a chart between measures.
- **Red text** that marks buyers who do worse than the average, with a note explaining it.
- **13 tooltip pages** that show more detail when a reader points at a chart.

---

## 3. The Report Pages

| Section | Pages | What it shows |
|---|---|---|
| **About This Report** | 1 | Dataset, page guide and key terms |
| **Executive Summary** | 1 | Key figures, monthly fill rates, orders by city and buyer, top 5 categories |
| **Order Target** | 4 | Summary, then in-full, on-time and OTIF orders against an earlier period |
| **Product Delivery** | 2 | Units delivered and not delivered; order lines early, on time and late |
| **Fill Rate** | 3 | Order, line and volume fill rate for a month, by day, city and category |

---

## 4. How Each Requirement Was Met

| Requirement | Page | Delivered by |
|---|---|---|
| Order results by buyer and city | Order Target: Summary | Buyer table and city bar chart |
| Buyers below target | Order Target: Summary | Red text for buyers below the average |
| Daily trend | Order Target: Summary | Daily chart with a three-way switch |
| Comparison with earlier periods | Order Target: In-Full, On-Time, OTIF | Comparison filter, growth cards and running total |
| Three fill rates against a target | Fill Rate: Order, Line, Volume | Gauge, gap to target and days above target |
| Fill rate by category and city | Fill Rate: Order, Line, Volume | Category chart with a target line, daily chart by city |
| Units by city and buyer | Product Delivery: Quantity | Donut charts and buyer table |
| Size of the shortages | Product Delivery: Quantity | Order lines grouped by missing quantity |
| Order lines on time and delayed | Product Delivery: Time | Buyer table, city chart and delivery timing treemap |
| Summary for leaders | Executive Summary | One-page overview |
| Guide for non-technical users | About This Report | Definitions with examples |

---

## 5. Key Findings

### Almost every unit arrives, but few orders arrive right
| Measure | Result |
|---|---|
| Units delivered (volume fill rate) | **96.58%** |
| Order lines in full (line fill rate) | **65.92%** |
| Orders in full (order fill rate) | **52.78%** |
| Orders on time | **59.03%** |
| Orders on time and in full (OTIF) | **29.02%** |

- The shortages are small but common. Of the 19,211 order lines that came up short, **58%** were missing 20 units or fewer.

### Late delivery is mostly about three buyers
| | H&M, Maxim and TNF | Other 12 buyers |
|---|---|---|
| Orders on time | **28.9%** | 71.9% |
| Order lines delayed | **73.5%** | 15.9% |
| OTIF orders | **15.4%** | 34.9% |

- These three buyers place 23% of order lines but receive **58%** of all delayed lines.
- Delays are short: half of the late lines came one day late, and 81% came within two days.

### Incomplete orders affect a different group
- Diesel, Erima, H&M, LANDS' END INC. and Spider receive only **42%** of their orders in full, against **58%** for the other buyers.
- H&M is in both groups and has the lowest OTIF rate, **13.75%**.

### Month and city make little difference
- The line fill rate stays between **65.7%** and **66.2%** in every month.
- OTIF by city runs from **27.8%** in Chattogram to **30.1%** in Sylhet.
- The gap between buyers is much larger, so the buyers are the place to start.

---

## 6. Quality Checks

- The 15 buyers add up to the report totals: 31,729 orders, 56,370 order lines, 16,747 in-full, 18,730 on-time and 9,208 OTIF orders.
- In-full and not in-full orders by city add up to all 31,729 orders.
- The five delivery timing groups add up to all 56,370 order lines, and the early and due-date groups add up to the 39,944 on-time lines.
- The short-delivered lines (19,211) agree with a line fill rate of 65.92%.

## 7. What to Keep in Mind

1. The data is a sample dataset. Buyer names are labels, and the results do not describe the real companies.
2. The fill rate target is the average of the whole period, not a goal set by the business. A month "above target" is better than the average, which may still be too low.
3. There is no data from September to February, so comparisons near the start of a season need care.
4. The report shows where orders fail. It does not record why, for example production, transport or stock.

---

## What This Project Shows

- Measuring delivery at **order, line and unit level**, and explaining why the results differ
- **Comparison and target measures** in DAX that the reader controls
- Making supply chain terms clear to **non-technical users**
- Moving from an overall figure to the **buyers that need attention**

[← Back to project introduction](README.md)
