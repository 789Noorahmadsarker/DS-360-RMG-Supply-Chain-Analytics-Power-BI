# Problem Statement and Requirements

[← Back to project introduction](README.md)

---

## Business Context

DS-360 supplies ready-made garments to 15 buyers through three cities: Dhaka, Chattogram and Sylhet. Its supply chain runs for six months each year, from March to August. Each order has a promised delivery date and can contain several products.

This is a personal project built on a sample dataset.

## Problem Statement

> The business cannot easily see **how many orders arrive complete and on time, which buyers are affected most, and whether the problem is missing products or late delivery**.

## Requirements

### 1. Order target
- In-full, on-time and OTIF orders by buyer and city
- Buyers whose orders were not delivered on target
- The daily trend
- Comparison with earlier periods

### 2. Fill rate
- Order, line and volume fill rates
- Each rate compared with a target
- Each rate by product category and city

### 3. Product delivery
- Units ordered, delivered and not delivered, by city and buyer
- Order lines on time and delayed, by city and buyer
- Buyers above the average for undelivered units or delayed lines

### 4. Executive summary
- Key figures for orders, order lines and units
- Orders by city, and in-full and on-time orders by buyer
- Top 5 product categories

### 5. Report design
- A page that explains the report and its terms to non-technical users
- One consistent design on every page
- Every main page sized 880 × 675 px

## Key Terms

| Term | Meaning |
|---|---|
| **Order line** | One product within an order |
| **In-Full (IF)** | The full ordered quantity arrived |
| **On-Time (OT)** | Delivered on or before the promised date |
| **OTIF** | Both on time and in full |
| **Order Fill Rate (ORFR)** | Share of orders delivered complete. This is the same measure as IF Order % |
| **Line Fill Rate (LIFR)** | Share of order lines delivered in full |
| **Volume Fill Rate (VOFR)** | Share of ordered units delivered |

An order counts as in full or on time only when **all** of its lines are.

**Example:** a buyer orders 100 T-shirts, 200 jeans and 100 shirts, and 20 jeans are missing. The volume fill rate is 95%, the line fill rate is 66.7%, and the order fill rate is 0%.

## Success Criteria

| Criterion | What good looks like |
|---|---|
| **Complete** | All four analyses and the design requirements are covered |
| **Clear** | A non-technical reader understands each term and page |
| **Accurate** | Orders, lines and units agree between pages |
| **Useful** | Weak buyers and weak months stand out at once |

## Data Used

| Area | Content |
|---|---|
| **Orders** | Order ID, buyer, product, ordered and delivered quantity |
| **Delivery** | Agreed and actual delivery date, with in-full and on-time status |
| **Buyers** | 15 buyers with 35 accounts, each linked to one city |
| **Products** | 60 products in 13 categories |

---

[Next: My Work and Solution →](MY_WORK.md)
