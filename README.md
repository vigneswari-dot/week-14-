# HOTEL BOOKING DATA VISUALIZATION AND REVENUE ANALYSIS

## 1. Introduction
This project focuses on analyzing hotel booking data using Python. It helps understand cancellation patterns, monthly arrival trends, room pricing, and revenue management insights through data visualization.

## 2. Objectives
- To analyze hotel cancellation rates.
- To identify monthly arrival trends.
- To study monthly ADR fluctuations.
- To understand lead time distribution.
- To identify peak and lowest arrival months.
- To provide revenue management recommendations.

## 3. Tools and Technologies Used
- **Programming Language:** Python
- **Platform:** Google Colab
- **Libraries:**
  - Pandas
  - Matplotlib
  - Seaborn

## 4. Dataset Description
The project uses the `cleaned_hotel_bookings.csv` dataset.

Important attributes:
- Hotel
- Market Segment
- Is Cancelled
- Arrival Date
- ADR (Average Daily Rate)
- Lead Time

## 5. Data Visualization and Analysis

### 5.1 Cancellation Analysis
Analyzed cancellation percentages based on market segment and hotel type using a bar chart.

### 5.2 Monthly Arrival Trends
- Converted arrival year and month into datetime format.
- Grouped bookings by month and hotel.
- Visualized monthly arrival trends using a line chart.

### 5.3 Monthly ADR Analysis
Analyzed monthly Average Daily Rate (ADR) fluctuations for different hotel types using a line chart.

### 5.4 Lead Time Distribution
Used a box plot to compare lead time distribution between cancelled and non-cancelled reservations.
Also calculated median lead time.

## 6. Revenue Management Insights
Identified:
- Cancellation rates.
- Peak arrival month.
- Lowest arrival month.
- Highest ADR.
- Lowest ADR.

## 7. Recommendations
1. Reduce cancellations using advance payments.
2. Optimize prices during peak seasons.
3. Manage room allocation carefully.
4. Use overbooking protection strategies.
5. Monitor advance booking patterns.

## 8. Conclusion
The Hotel Booking dataset was successfully analyzed using Python visualization libraries. Different charts were created to understand cancellation rates, monthly arrivals, ADR fluctuations, and lead time distribution. The analysis provides useful insights for improving hotel booking management and revenue strategies.
