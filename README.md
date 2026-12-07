# 🌍 Travel and Tourism Analysis – Power BI Dashboard

## 📌 Project Overview

The **Travel and Tourism Analysis Dashboard** is an interactive Power BI project designed to analyze travel bookings, customer information, hotel ratings, trip costs, destinations, payment methods, and transportation types.

The main objective of this project is to transform travel and tourism data into meaningful insights using data visualization, interactive filters, and DAX calculations.

## 🎯 Project Objectives

- Analyze total travel bookings and trip costs.
- Understand customer and hotel ratings.
- Identify popular travel destinations.
- Analyze traveller counts by payment method.
- Compare trip costs across transportation types.
- Explore booking status and customer booking details.
- Create interactive visualizations using Power BI.

## 🛠️ Tools and Technologies

- **Power BI Desktop** – Dashboard development and visualization.
- **DAX (Data Analysis Expressions)** – Measures and calculations.
- **Data Visualization** – Charts, KPI cards, tables, and slicers.

## 📊 Dashboard KPIs

The dashboard contains the following key performance indicators:

| KPI | Value |
|---|---:|
| Total Bookings | 1K |
| Total Trip Cost | 228M |
| Minimum Cost | 11K |
| Customer Rating Total | 2.32K |
| Number of Travellers | 6K |
| Hotel Rating Total | 2.95K |

## 📈 Dashboard Visualizations

The dashboard includes the following visualizations:

1. **Customer Rating by Hotel Name** – Analyzes customer rating totals across hotels.
2. **Hotel Rating by Booking Status** – Displays hotel rating totals across booking statuses.
3. **Travellers by Payment Method** – Compares traveller counts across different payment methods.
4. **Trip Cost by Destination City** – Shows the distribution of trip costs across destinations.
5. **Trip Cost by Transportation Type** – Compares trip expenses for Flight, Train, and Car.
6. **Booking Details Table** – Displays customer name, booking status, cancellation status, meal plan, and trip cost.

## 🧮 DAX Functions Used

The following DAX measures were created for the dashboard.

### 1. Amber Stay

```dax
Amber stay =
CALCULATE(
    SUM('Travel And Tourism'[Hotel_Rating]),
    'Travel And Tourism'[Hotel_Name] = "Amber Heritage Stay"
)
```

**Purpose:** Calculates the total hotel rating for Amber Heritage Stay.

### 2. Filter

```dax
Filter =
CALCULATE(
    SUM('Travel And Tourism'[Total_Trip_Cost]),
    FILTER(
        'Travel And Tourism',
        'Travel And Tourism'[Total_Trip_Cost] > 10
    )
)
```

**Purpose:** Calculates the total trip cost for records where the trip cost is greater than 10.

### 3. Maximum Trip Cost

```dax
max =
MAX('Travel And Tourism'[Total_Trip_Cost])
```

**Purpose:** Finds the maximum trip cost in the dataset.

### 4. Minimum Trip Cost

```dax
Minmum_cost =
MIN('Travel And Tourism'[Total_Trip_Cost])
```

**Purpose:** Finds the minimum trip cost in the dataset.

## 🎛️ Interactive Filters (Slicers)

The dashboard provides interactive slicers to filter the data based on:

- Customer Name
- Destination City
- Transportation Type
- Hotel Name
- Customer City

A **Clear All Slicers** button is also available to reset the filters.

## 🔍 Key Insights

- The dashboard represents approximately 1K bookings.
- Total trip cost is approximately 228M.
- Flight transportation contributes the highest trip cost.
- UPI has the highest traveller count among the displayed payment methods.
- London, Male, Paris, Dubai, and Bali are among the destinations with higher trip costs.
- Completed bookings account for the largest share of the hotel-rating total displayed by booking status.

## 💡 Learning Outcomes

Through this project, I gained practical experience in:

- Power BI dashboard development.
- Data analysis and visualization.
- Creating KPI cards.
- Writing DAX measures.
- Using CALCULATE, SUM, FILTER, MAX, and MIN functions.
- Implementing interactive slicers.
- Analyzing business data and generating insights.

## 🏁 Conclusion

This Travel and Tourism Power BI project demonstrates how raw travel data can be transformed into an interactive dashboard for business analysis.

It helps understand booking trends, customer ratings, travel expenses, payment methods, destinations, and transportation costs.

This project improved my practical knowledge of Power BI, DAX functions, and data visualization.

---

**Project Category:** Data Analytics / Business Intelligence  
**Tool:** Microsoft Power BI  
**Project Name:** Travel and Tourism Analysis Dashboard
