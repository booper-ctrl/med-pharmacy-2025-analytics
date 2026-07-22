# KPI Catalog

The full list of measures and KPIs defined for the dashboard, grouped by the area of the
business they support. Each maps 1:1 to a DAX measure documented in `05_dax_measures.md`.

## 1. Operations
| Measure | KPI |
|---|---|
| Product SKU Tracking | No. of active SKUs in stock |
| Stockout Rate | No. of stockouts per product per month |
| Distribution Efficiency | Units delivered ÷ units dispatched × 100 |
| Distribution Efficiency (coverage) | No. of facilities served per region |

## 2. HR / Workforce
| Measure | KPI |
|---|---|
| Headcount by Department | No. of staff per department |
| Staff Productivity | Revenue ÷ total employees |
| Absenteeism Rate | Days absent ÷ working days × 100 |
| Payroll Cost Ratio | Total payroll ÷ total revenue × 100 |

## 3. Expenses
| Measure | KPI |
|---|---|
| Opex vs. Revenue Ratio | Opex ÷ revenue × 100 |
| Cost vs. Budget Variance | Actual spend vs. budgeted spend |
| Departmental Spend | Total cost per department |
| Supplier Payments | Total payments per supplier |

## 4. Purchasing
| Measure | KPI |
|---|---|
| Supplier Lead Time | Avg days from order to delivery |
| Order Accuracy | Orders received correctly ÷ total orders × 100 |
| Purchase Price Variance | Actual price vs. standard price per unit |
| Delivery Reliability | On-time deliveries ÷ total deliveries × 100 |

## 5. Sales Performance
| Measure | KPI |
|---|---|
| Revenue by Region & Channel | Total sales by region and channel |
| Sales Growth Rate | % change in revenue MoM & YoY |
| Top / Bottom Products | Top & bottom products by revenue |

## 6. Stock Management
| Measure | KPI |
|---|---|
| Stockout Frequency | No. of stockouts per product per month |
| Inventory Days on Hand | Days of stock remaining |
| Expiry Risk Rate | % of stock expiring within 90 days |

## 7. Regional Performance
| Measure | KPI |
|---|---|
| Revenue per Facility | Revenue ÷ no. of facilities |
| Stock Efficiency by Region | Units sold ÷ units stocked |
| Cost per Unit Distributed | Distribution cost ÷ units delivered |

## Financial Overview
| Measure | KPI |
|---|---|
| Net Income | Revenue − total expenses |
| Cost vs. Revenue Growth | MoM cost vs. revenue trend |
| Top 3 Cost Drivers | Highest cost categories by value |

## Dashboard flag rules

These are the alert thresholds the dashboard applies to the KPIs above:

- 🔴 **Profitability alert** — costs growing faster than revenue
- 🟠 **Workforce risk alert** — absenteeism > 5%
- 🟡 **Supply chain alert** — stockout frequency rising
