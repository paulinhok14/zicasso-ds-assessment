# Zicasso Travel Customer Analysis

<img src="imgs/zicasso.png" alt="Zicasso Logo" width="450"/>

handcrafted travel out of a zillion possibilities.

## Overview

This project analyzes Zicasso travel customer data to uncover patterns in customer behavior, identify factors influencing repeat purchases, and provide actionable business insights. The analysis covers data cleaning, exploratory data analysis (EDA), statistical evaluation, and key recommendations for customer retention and marketing.

---

## 1. Data Cleaning

**Steps taken:**
- **Missing values:**  
  - Age group columns (`adult_age_groups`, `child_age_groups`) were filled with "Unknown" or "None" based on the number of travelers.
  - Rows with "Unknown" in `child_age_groups` were dropped (very few).
- **Data type conversions:**  
  - Date columns were converted to datetime.
  - `total_budget` was cleaned (commas removed) and converted to float.
- **Feature engineering:**  
  - Calculated new features: `days_to_match_tr`, `booking_lead_time`, `price_per_night`, `price_per_person`, `num_countries`, `departure_month`, and `trip_has_children`.
  - One-hot encoding for age group columns.
  - Mapped countries to categories for further analysis.

---

## 2. Exploratory Data Analysis (EDA)

**Key visualizations:**

<p align="center">
  <img src="imgs/booking_leadtime.png" alt="Booking Lead Time Distribution" width="1000"/>
</p>
<p align="center"><em>Booking lead time for repeat vs. non-repeat travelers.</em></p>

<p align="center">
  <img src="imgs/budget_flexibility.png" alt="Budget Flexibility Distribution" width="1000"/>
</p>
<p align="center"><em>Budget flexibility comparison between groups.</em></p>

<p align="center">
  <img src="imgs/price_per_person.png" alt="Price per Person Distribution" width="1000"/>
</p>
<p align="center"><em>Price per person for both groups.</em></p>

<p align="center">
  <img src="imgs/seasonality.png" alt="Seasonality by Departure Month" width="1000"/>
</p>
<p align="center"><em>Trip seasonality by group (departure month).</em></p>

**Findings:**
- Most travelers are one-time buyers (about 88%).
- Repeat and non-repeat travelers have similar distributions for most numerical features.
- Budget flexibility and seasonality show visible differences between groups.

---

## 3. Statistical Evaluation

**Tests performed:**
- **t-tests** for numerical variables (e.g., total budget, trip duration, price per night, booking lead time, price per person, description length).
- **Chi-squared tests** for categorical variables (e.g., trip_has_children, budget_flexibility, departure_month).

<p align="center">
  <img src="imgs/statistical_tests.png" alt="Statistical Tests over DataSet Metrics" width="500"/>
</p>
<p align="center"><em>Statistical Tests over important DataSet Metrics.</em></p>

**Significant results:**
- **Booking Lead Time:** Non-repeat travelers book further in advance (mean: 181 days) than repeat travelers (mean: 168 days), p < 0.05.
- **Price per Person:** Significant difference between groups, but non-repeat travelers pay more per person on average.
- **Budget Flexibility:** Travelers with a restricted budget are less likely to become repeat customers.
- **Seasonality:** The timing of trips throughout the year differs significantly between groups.

**Non-significant results:**  
- No significant differences in total budget, trip duration, price per night, description length, or presence of children.

---

## 4. Key Insights

- **Price Sensitivity:** The greatest potential for increasing repeat business lies with customers who are more price-sensitive. Travelers with a restricted budget are proportionally less likely to become repeat customers.
- **Booking Patterns:** Non-repeat travelers tend to book further in advance, suggesting different planning behaviors.
- **Budget Flexibility:** Retention strategies such as discount coupons or benefit programs may be effective for price-sensitive segments.
- **Seasonality:** While seasonality differs, no clear trend was found to identify potential repeat travelers based on trip timing alone.

---

## 5. Recommendations

- **Target price-sensitive customers** with tailored offers, discounts, or loyalty programs to encourage repeat bookings.
- **Develop a customer segmentation model** using additional features (e.g., traveler origin, demographics) to enable more personalized marketing and retention strategies.
- **Monitor booking lead times** and consider targeted follow-ups for customers who book far in advance.
- **Continue to analyze seasonality** and other behavioral patterns as more data becomes available.

---

## 6. Visual Examples

_See the notebook for all charts and code. Example visualizations include:_
- Histograms comparing total budget and booking lead time
- Bar charts for budget flexibility
- Line plots for seasonality by departure month

---

## 7. Files

- `notebooks/1_full_travel_customer_analysis.ipynb`: Full analysis, code, and visualizations.
- `data/`: Raw and processed datasets.

