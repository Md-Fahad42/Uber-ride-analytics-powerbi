# Uber Ride Analytics Dashboard

A Power BI dashboard built to analyze ride-booking data and understand ride volume, revenue, vehicle performance, customer ratings, and booking behavior.

I used MySQL for data analysis and Power BI for data modeling, DAX calculations, and dashboard development.

## What this project looks at
<img width="373" height="218" alt="image" src="https://github.com/user-attachments/assets/1e6e2762-e400-4728-933f-d14bc9aabb19" />


The dashboard focuses on a few practical business questions:

- How does ride volume change across the month?
- What is the overall booking status distribution?
- Which vehicle types account for the highest ride distance?
- How do customer ratings vary across vehicle types?
- Which payment methods contribute the most to successful booking value?
- Who are the top customers by booking value?

## Key Metrics

- Total Bookings
- Total Booking Value
- Total Revenue
- Average Customer Rating
- Average Ride Distance

## Tools Used

- MySQL
- Power BI
- Power Query
- DAX
- SQL

## Dashboard Highlights

### Ride Volume
Daily ride volume is used to understand booking activity throughout the month.

### Booking Status
A breakdown of booking statuses helps identify the proportion of successful and cancelled rides.

### Vehicle Performance
Vehicle types are compared using total ride distance to understand ride utilization.

### Customer Experience
Average customer ratings are compared across vehicle categories.

### Payment Analysis
Booking value from successful rides is analyzed by payment method.

### Customer Value
The dashboard highlights the top five customers based on total booking value.

## DAX Measures

Some of the measures used in the dashboard:

```DAX
Total Booking Value =
SUM('July'[Booking_Value])

Total Revenue =
CALCULATE(
    SUM('July'[Booking_Value]),
    'July'[Booking_Status] = "Success"
)

Average Customer Rating =
AVERAGE('July'[Customer_Rating])

Average Ride Distance =
AVERAGE('July'[Ride_Distance])
