

# SwiftRoute Logistics Performance Dashboard

## 📌 Project Overview
SwiftRoute Logistics is a comprehensive data analysis project designed to optimize supply chain operations. By leveraging a **MySQL** database for robust data management and interactive visualizations, this project tracks key performance indicators (KPIs) across four critical domains: **Drivers, Hubs, Vehicles, and General Business Operations.**

The goal of this dashboard is to identify bottlenecks in delivery times, monitor fleet health, and improve overall customer satisfaction (CSAT).

## 🛠️ Tech Stack
* **Database:** MySQL (Relational Schema Design, Data Cleaning, and Complex Queries)
* **Visualization:** [Insert Tool: e.g., Power BI / Tableau / Excel]
* **Data Source:** Logistics shipment logs, driver performance records, and vehicle maintenance data.

---

## 📊 Key Insights & Features

### 1. Business Operations Overview
**Total Orders:** Tracked over 27,900+ orders with a 4.57% month-over-month growth.
**On-Time Delivery (OTD):** Maintained a steady rate of ~79.60%.
**Customer Satisfaction:** Monitoring a CSAT score of 84.4%.

### 2. Hub Performance
Analyzed **6 major hubs** (Houston, Dallas, Austin, San Antonio, Fort Worth, and El Paso).
**Efficiency Tracking:** Identified that Houston Hub leads in performance (80.46%), while Dallas Hub operates at the highest capacity.
]**Processing Time:** Most hubs average 36 hours to process an order.

### 3. Driver Analytics
**Experience vs. Rating:** Correlated years of experience with performance ratings to identify training needs.
**Delay Monitoring:** Identified top drivers contributing to delays (e.g., John Moore at 42.9%) to streamline accountability.

### 4. Vehicle & Fleet Management
**Fleet Composition:** Managing 45 vehicles, with 73.33% currently active and 26.67% in maintenance.
**Model Performance:** The **Freightliner M2** is the workhorse of the fleet, handling the highest volume of orders.
**Breakdown Analysis:** Tracked breakdowns by vehicle age and model to inform replacement cycles.

---

## 💾 Database Schema (MySQL)
The project utilizes a relational database to store:
* `Orders`: Logistics details, timestamps, and hub IDs.
* `Drivers`: Profiles, experience years, and performance ratings.
* `Vehicles`: Model types, status (Active/Maintenance), and breakdown logs.
* `Hubs`: Capacity and location data.



## 🚀 Recommendations
Based on the data, the project suggests:
1.  **Capacity Expansion:** Increase resources at the Dallas Main Hub due to high order volume.
2.  **Targeted Training:** Conduct performance workshops for drivers with high delay rates.
3.  **Fleet Renewal:** Implement a proactive maintenance or replacement schedule for aging vehicle models.

---

## 📂 Project Structure
```text
├── Data/               # Raw and Cleaned Datasets
├── SQL_Queries/        # MySQL scripts for data extraction & analysis
├── Dashboards/         # Exported PDF/Images of the dashboard
└── README.md           # Project Documentation
```

