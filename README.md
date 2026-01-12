# 🚚 Hyperlocal Demand Forecasting & Capacity Planning

## 📌 Project Overview
Hyperlocal food delivery platforms operate in highly dynamic environments where order demand varies significantly across zones, time slots, weekends, and external conditions.  
This project demonstrates how **data analytics and forecasting** can be used to convert raw operational data into **actionable capacity planning decisions**.

The project simulates a real-world food delivery environment similar to platforms like Zomato, Swiggy, and Blinkit.

---

## 🎯 Business Problem
Food delivery companies often face:
- Rider shortages during peak hours  
- Increased delivery times and SLA breaches  
- Inefficient rider allocation across zones  

**Goal:**  
Use historical demand data to:
1. Understand demand patterns  
2. Identify peak-hour and zone-wise stress  
3. Forecast future demand  
4. Translate forecasts into rider capacity requirements  

---

## 🧠 Key Objectives
- Perform exploratory data analysis (EDA) on hyperlocal delivery data  
- Analyze zone-wise and time-based demand variation  
- Evaluate delivery performance and SLA risk  
- Build short-term demand forecasts  
- Convert demand forecasts into operational capacity planning insights  

---

## 📊 Dataset Description
The dataset represents **hourly food delivery demand** across multiple zones.

**Key columns:**
- `order_date` – Date of order  
- `order_hour` – Hour of day (0–23)  
- `zone_id` – Delivery zone  
- `order_volume` – Number of orders  
- `avg_delivery_time_min` – Average delivery time  
- `is_weekend` – Weekend indicator  
- `weather` – Weather condition  

> Note: The dataset is **synthetic but realistic**, designed to reflect real hyperlocal delivery patterns.

---

## 🔍 Analysis Workflow
### 1️⃣ Executive Overview
- Overall demand volume and average hourly load  
- Identification of lunch and dinner peak hours  
- Weekend demand contribution  

### 2️⃣ Zone-Wise & Peak-Hour Analysis
- Comparison of demand across zones  
- Hour × zone demand heatmaps  
- Weekday vs weekend demand behavior  

### 3️⃣ Delivery Performance & SLA Analysis
- Relationship between demand and delivery time  
- Peak-hour delivery delays  
- SLA breach analysis under high demand  

### 4️⃣ Demand Forecasting & Capacity Planning
- Short-term demand forecasting using time-series smoothing  
- Translation of demand forecasts into rider requirements  
- Identification of peak-hour rider capacity gaps  

---

## 🛠️ Tools & Technologies
- **Python:** Pandas, NumPy, Matplotlib, Seaborn  
- **Power BI:** Interactive dashboards & capacity planning views  
- **Jupyter Notebook / VS Code / Google Colab**  
- **CSV files** for data exchange  

---

## 📈 Key Insights
- Demand follows a clear **bimodal pattern** (lunch & dinner peaks)  
- High-demand zones show greater volatility and SLA risk  
- Delivery times increase significantly during peak hours  
- Forecast-based planning reveals **15–25% rider shortfall** during peak demand windows  
- Zone-specific capacity planning is more efficient than uniform staffing  

---

## 📁 Repository Structure
```
├── README.md
├── Hyperlocal_Demand_Forecasting_and_Capacity_Planning.ipynb
├── Hyperlocal_Food_Delivery_Demand.csv
├── Demand_Forecast_Output.csv
├── Rider_Capacity_Planning.csv
└── dashboards/
```

---

## 🚀 How to Run the Project
1. Open the notebook in **VS Code / Jupyter / Google Colab**
2. Ensure the CSV file is in the same directory
3. Run all cells to reproduce the analysis
4. View dashboards separately in Power BI (screenshots included)

---

## 📌 Conclusion
This project demonstrates an **end-to-end analytics workflow** — from descriptive analysis to demand forecasting and operational capacity planning — reflecting real-world challenges in hyperlocal delivery systems.

---

## 👤 Author
**Rahul Kumar Saini**  
Production & Industrial Engineering | Supply Chain & Data Analytics
