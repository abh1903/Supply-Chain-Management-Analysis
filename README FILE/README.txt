🚚 Supply Chain Management Cost Analysis Project
📌 Project Overview

This project focuses on Supply Chain & Logistics Cost Analysis, where the objective is to compare expected courier charges with actual billed charges and identify overcharged and undercharged orders.

The analysis helps businesses detect billing discrepancies, optimize logistics costs, and improve courier performance monitoring.

🎯 Business Problem

Courier companies often charge incorrectly due to:

Incorrect weight slabs

Zone mismatches

Overestimated charged weight

This project identifies such issues at order level using data analytics.

🗂️ Dataset Description

The project uses the following datasets:

Order Report – Order ID, SKU, Order Quantity

SKU Master – SKU-level weight details

Pincode Zones – Mapping of warehouse & customer pincodes to zones

Courier Rates – Zone-wise fixed & additional charges

Courier Invoice – Actual billed weight & amount

🔧 Tools & Technologies Used

Python (Pandas, NumPy)

Data Visualization (Matplotlib, Seaborn, Plotly)

Power BI (Interactive Dashboard)

Excel

Jupyter Notebook

🔄 Project Workflow

Data loading & cleaning

Merging multiple datasets

Calculating actual shipment weight

Applying weight slab logic (0.5 KG)

Calculating expected courier charges

Comparing expected vs billed charges

Identifying overcharged & undercharged orders

Building Power BI dashboard

📊 Key Insights

Total Expected Charge: ₹10.45K

Total Billed Charge: ₹13.65K

Total Difference: ₹3.20K

Overcharged Orders: 87

Undercharged Orders: 37

Maximum discrepancies observed due to zone mismatch and higher charged weight slabs

📈 Power BI Dashboard

The dashboard includes:

Expected vs Billed charges comparison

Zone-wise overcharged & undercharged orders

Order-level charge difference trends

Weight slab comparison

Courier performance analysis

📁 Output Files

final_order_table.xlsx – Final reconciled order-level data

Power BI dashboard (.pbix)

Visual insights & charts