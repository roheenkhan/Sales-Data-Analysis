# Sales-Data-Analysis-Dashboard


## Problem Statement

This dashboard helps businesses analyze their sales performance and understand the factors influencing revenue and profitability. It provides insights into total sales, net sales, profit, quantity sold, customer purchasing patterns, and product performance.

Through interactive visualizations and key performance indicators (KPIs), businesses can identify their best-performing products, monitor sales trends, evaluate discount impacts, and understand customer behavior. These insights help organizations make data-driven decisions, improve sales strategies, and increase overall profitability.

## Dataset

The dataset contains sales transaction records with information about orders, customers, products, promotions, quantities sold, pricing, discounts, net sales, and profit.

**Key Columns:**
- Order ID
- Date
- Customer ID
- Promotion ID
- Product ID
- Units Sold
- Price per Unit
- Total Sales
- Discount Percentage
- Discount Value
- Net Sales
- Profit

## Tools & Technologies Used

- **Power BI:** Dashboard creation and data visualization.
- **Power Query:** Data cleaning and transformation.
- **DAX:** Creating calculated measures and KPIs.
- **Microsoft Excel:** Dataset inspection and preprocessing.

## Data Analysis & Dashboard Features

### 1. Key Performance Indicators (KPIs)

The dashboard provides an overview of important business metrics:

- Total Net Sales
- Total Profit
- Total Quantity Sold

<img width="577" height="319" alt="powerbi1" src="https://github.com/user-attachments/assets/ed04c0c8-0fd9-49d7-9154-a07b9621b912" />

### 2. Sales Analysis

Analyzes sales performance across different time periods to identify trends, growth patterns, and changes in revenue.

<img width="571" height="123" alt="powerbi2" src="https://github.com/user-attachments/assets/ece9ca55-94ed-4835-b3a1-3d4d123c8842" />

### 3. Profit Analysis

Provides insights into overall profitability and helps identify products or periods contributing the most to business profit.

<img width="193" height="189" alt="powerbi4" src="https://github.com/user-attachments/assets/120dd2cf-d97e-4073-9e88-e8b7c704e959" />

### 4. Quantity Analysis

Examines the total number of units sold to understand product demand and customer purchasing patterns.

<img width="395" height="233" alt="powerbi3" src="https://github.com/user-attachments/assets/c309d814-622d-41c2-a0ed-98ff0055e64e" />

### 5. Discount Analysis

Analyzes discount percentages and discount values to understand how promotional offers affect net sales and profitability.

<img width="185" height="109" alt="powerbi5" src="https://github.com/user-attachments/assets/981b9273-16f9-4693-b32b-add8188ea1b6" />

## DAX Measures

The following DAX measures were created to calculate the key performance indicators:

**1. Sum of Net Sales**
```dax
Sum of Net Sales =
CALCULATE(
    SUM('Fact'[net sales]),
    ALL('Date Table 1'),
    USERELATIONSHIP(
        'Date Table 2'[Date],
        'Fact'[Date (dd/mm/yyyy)]
    )
)
```

**2. Total Profit**
```dax
Total Profit =
CALCULATE(
    SUM('Fact'[profit]),
    ALL('Date Table 1'),
    USERELATIONSHIP(
        'Date Table 2'[Date],
        'Fact'[Date (dd/mm/yyyy)]
    )
)
```

**3. Total Quantity**
```dax
Total Quantity =
CALCULATE(
    SUM('Fact'[Units Sold]),
    ALL('Date Table 1'),
    USERELATIONSHIP(
        'Date Table 2'[Date],
        'Fact'[Date (dd/mm/yyyy)]
    )
)
```

## Key Insights

- Evaluated overall sales performance using net sales and profit metrics.
- Analyzed product demand through total units sold.
- Examined the relationship between discounts, sales, and profitability.
- Used date-based analysis to understand sales performance over time.
- Created an interactive dashboard to support business decision-making.

## Dashboard Preview

<img width="578" height="328" alt="powerbi6" src="https://github.com/user-attachments/assets/c8f9191e-b1d3-4b75-b621-f9f95b737e85" />
<img width="578" height="328" alt="powerbi7" 
src="https://github.com/user-attachments/assets/ed6ab7b0-92a9-4efb-a8cd-6284a2b2097d" />

## Conclusion

This Sales Data Analysis Dashboard provides a comprehensive overview of business sales performance through interactive visualizations and DAX-based calculations. It helps users monitor important business metrics, identify sales trends, evaluate profitability, and understand the impact of discounts.

The project demonstrates practical skills in data cleaning, data modeling, DAX calculations, and interactive dashboard development using Power BI.
