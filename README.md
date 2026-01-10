# NYC Yellow Taxi Fare Analysis (A/B Testing Project)

## 📌 Project Overview

This project analyzes New York City Yellow Taxi trip data (2017) to investigate whether **payment method (credit card vs cash)** is associated with a difference in the **average fare amount**.

Using **exploratory data analysis (EDA)** and **statistical hypothesis testing (Welch’s t-test)**, the project demonstrates a real-world business question often faced by transportation and fintech stakeholders.

The project is designed to showcase:

* Practical data cleaning and exploration using **Pandas**
* Application of **inferential statistics** using **SciPy**
* Clear business interpretation of statistical results
* Awareness of **assumptions, limitations, and bias** in observational data

---

## 🎯 Business Question

> **Is there a statistically significant difference in the average fare amount between customers who pay with credit cards and those who pay with cash?**

---

## 🗂 Dataset Description

* **Source:** NYC Yellow Taxi Trip Data (2017)
* **Rows:** 22,699 trips
* **Key Columns Used:**

  * `fare_amount`
  * `payment_type` (1 = Credit Card, 2 = Cash)
  * `trip_distance`
  * `passenger_count`

The dataset contains trip-level transactional data including pickup/dropoff timestamps, distances, fare components, and payment methods.

---

## 🔍 Exploratory Data Analysis (EDA)

Initial exploration included:

* Dataset shape and structure
* Summary statistics (`describe()`)
* Identification of invalid or extreme values (negative fares, zero distances)
* Distribution of payment types

Average fare by payment type:

| Payment Type | Mean Fare ($) |
| ------------ | ------------- |
| Credit Card  | ~13.43        |
| Cash         | ~12.21        |

This initial comparison suggested a potential difference, which was formally tested using hypothesis testing.

---

## 🧪 Hypothesis Testing

### Null Hypothesis (H₀)

There is **no difference** in the average fare amount between customers who pay with credit cards and those who pay with cash.

### Alternative Hypothesis (H₁)

There **is a difference** in the average fare amount between customers who pay with credit cards and those who pay with cash.

### Test Used

* **Welch’s Two-Sample t-test** (`scipy.stats.ttest_ind`)
* Chosen due to:

  * Unequal variances
  * Unequal sample sizes

### Results

* **t-statistic:** 6.87
* **p-value:** 6.8 × 10⁻¹²
* **Significance Level (α):** 0.05

### Decision

Since the p-value is **far below 0.05**, we **reject the null hypothesis**.

✅ There is a **statistically significant difference** in average fare amounts between credit card and cash payments.

---

## 💡 Key Business Insight

Customers who pay using **credit cards tend to have higher average fares** than customers who pay with cash.

**Potential business implication:**

* Encouraging digital payments (credit cards, wallets) may correlate with higher revenue per trip.

---

## ⚠️ Important Assumptions & Limitations

This analysis is **observational**, not a controlled experiment. Several important limitations must be acknowledged:

1. **No true random assignment**

   * Passengers were not randomly forced to use a payment method.
   * Therefore, this is **not a true A/B test**.

2. **Reverse causality is likely**

   * Higher fares may cause passengers to prefer credit cards (due to cash availability), not the other way around.

3. **Confounding variables not controlled**

   * Trip distance
   * Trip duration
   * Location
   * Time of day

4. **Correlation ≠ Causation**

   * The results show association, not proof that payment method causes higher fares.

---

## 🛠 Tools & Libraries

* Python
* Pandas
* NumPy
* SciPy

---

## 📈 Possible Improvements & Next Steps

* Control for trip distance using regression analysis
* Perform multivariate modeling (OLS / GLM)
* Visualize distributions (boxplots, KDE)
* Segment analysis by distance or location
* Extend analysis to include tips and total amount

---

## 👤 Author

**Taha Hussein**
Aspiring Data Analyst | Python • Statistics • Data Visualization

---

## ⭐ Why This Project Matters

This project demonstrates not only technical skills, but also **analytical thinking**, **statistical reasoning**, and **business awareness** — all critical skills for a professional data analyst.
