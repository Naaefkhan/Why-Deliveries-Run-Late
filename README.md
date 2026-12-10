
# 🚚 Why Deliveries Run Late? | Logistics Data Analytics & Predictive Modeling

An end-to-end data analytics project investigating delivery delays, estimating delivery times, predicting late deliveries, and understanding their impact on customer satisfaction.

Analyzed **25,000 delivery records** using Python, statistical analysis, and machine learning to uncover operational patterns and translate data into actionable business recommendations.


## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Business Questions](#-business-questions)
- [Key Findings](#-key-findings)
- [Analysis and Methodology](#-analysis-and-methodology)
- [Business Recommendations](#-business-recommendations)
- [Dataset and Data Cleaning](#-dataset-and-data-cleaning)
- [Technology Stack](#-technology-stack)
- [Project Structure](#-project-structure)
- [Limitations and Future Improvements](#-limitations-and-future-improvements)

---

## 🎯 Project Overview

Late deliveries affect operational efficiency, customer experience, and logistics performance.

This project explores a logistics dataset containing **25,000 delivery records** to investigate the factors associated with delays and build predictive models that can support delivery planning.

The analysis combines:

- Exploratory Data Analysis (EDA)
- Statistical hypothesis testing
- Delivery time prediction using Linear Regression
- Delay prediction using Logistic Regression
- Model evaluation and business interpretation

The objective is to move from understanding historical delivery performance to identifying opportunities for proactive intervention.

## 🔍 Business Questions

| # | Business Question | Analytical Approach |
|---|---|---|
| 1 | What conditions are associated with delivery delays? | EDA and Chi-Square Test |
| 2 | How accurately can delivery time be estimated at dispatch? | Linear Regression |
| 3 | Can potentially late deliveries be identified in advance? | Logistic Regression |
| 4 | How do delivery delays affect customer satisfaction? | Comparative Analysis |

---

## 📊 Key Findings

| Business Metric | Result |
|---|---|
| Dataset size | 25,000 delivery records |
| Highest delay rate | 41.5% under stormy weather |
| Lowest delay rate | 16.0% under cold weather |
| Delivery time prediction | MAE: 1.28 hours |
| Regression model performance | R²: 0.73 |
| Delay classification accuracy | 89.8% |
| Delayed delivery precision | 0.81 |
| Delayed delivery recall | 0.81 |
| On-time customer rating | 4.21 / 5 |
| Delayed customer rating | 2.18 / 5 |

### Key Takeaways

- Weather conditions show a strong association with delivery delays.
- Vehicle type and region have nearly identical delay rates.
- Dispatch-time information can estimate delivery duration with moderate accuracy.
- The classification model identifies approximately 81% of delayed deliveries.
- Delayed deliveries receive substantially lower customer ratings.

---

## 🔬 Analysis and Methodology

### 1. Factors Influencing Delivery Delays

**Business Objective:** Identify the conditions under which deliveries are more likely to be delayed.

**Approach:**
- Compared delivery delay rates across different weather conditions.
- Evaluated differences across vehicle types and delivery regions.
- Applied a Chi-Square Test of Independence to assess the relationship between weather and delivery delays.

**Delay Rate by Weather Condition**

| Weather Condition | Delayed Deliveries |
|---|---:|
| Stormy | 41.5% |
| Rainy | 37.4% |
| Foggy | 30.3% |
| Clear | 17.4% |
| Hot | 17.1% |
| Cold | 16.0% |

**Statistical Test Results**

- Chi-Square Statistic: 1354.5
- Degrees of Freedom: 5
- P-value: Approximately 1 × 10⁻²⁹⁰

**Finding:**

Weather is the clearest observed factor associated with delivery delays. Stormy and rainy conditions have substantially higher delay rates than clear weather.

Vehicle types have delay rates between 26–27%, while regions also show differences of approximately 26–27%.

**Business Implication:** Logistics teams could consider additional dispatch buffers during adverse weather conditions.

**Limitation:** This establishes an association, not causation. Unobserved factors such as routes, traffic, and seasonal patterns may also influence delays.

### 2. Delivery Time Estimation Using Linear Regression

**Business Objective:** Estimate how long a delivery will take using information available at dispatch.

**Approach:**

Built and compared three regression models using the same train/test split.

**Features Used:**
- Delivery distance
- Package weight
- Delivery partner
- Package type
- Vehicle type
- Delivery mode
- Region
- Weather condition

To prevent data leakage, outcome-related columns such as `delayed`, `delivery_status`, and `delivery_rating` were excluded from the input features.

**Model Performance**

| Model | MAE (hours) | RMSE (hours) | R² |
|---|---:|---:|---:|
| Mean Baseline | 2.51 | 3.11 | 0.00 |
| Linear Regression (2 Features) | 1.84 | 2.27 | 0.47 |
| Linear Regression (All Features) | **1.28** | **1.62** | **0.73** |

**Finding:**

The Linear Regression model using all dispatch-time features performs considerably better than the baseline.

- Average absolute prediction error: 1.28 hours.
- Approximately 49% lower MAE than the mean baseline.
- R² of 0.73 indicates that the model explains approximately 73% of the variation in delivery time on the test set.

**Business Implication:** Delivery time estimates can support more realistic delivery planning and scheduling.

**Limitation:** Approximately 27% of the variation remains unexplained. Route-level, traffic, and driver information could improve future predictions.

### 3. Predicting Late Deliveries Using Logistic Regression

**Business Objective:** Identify deliveries that are likely to be delayed before the delivery takes place.

**Approach:**

Developed a Logistic Regression classification model using dispatch-time features to predict `delay_target`:

- `1` = Delayed
- `0` = On-time

The dataset was divided into training and testing sets using stratified sampling to preserve the original class distribution.

Model accuracy was compared against a majority-class baseline to account for class imbalance.

**Confusion Matrix**

| Actual / Predicted | On-time | Delayed |
|---|---:|---:|
| Actually On-time | 3,408 | 258 |
| Actually Delayed | 254 | 1,080 |

**Model Evaluation**

| Metric | Model Performance |
|---|---:|
| Accuracy | **89.8%** |
| Baseline Accuracy | 73.3% |
| Precision (Delayed) | **0.81** |
| Recall (Delayed) | **0.81** |

**Finding:**

The classifier correctly identifies approximately 81% of delayed deliveries.

- Precision of 0.81 means approximately 81% of deliveries flagged as delayed are actually delayed.
- Recall of 0.81 means the model identifies approximately 81% of all delayed deliveries.
- Approximately 19% of flagged deliveries are false alarms.

**Business Implication:** The model could serve as an early-warning mechanism, allowing logistics teams to prioritize potentially delayed orders for review.

**Limitation:** Before operational deployment, the model should be validated on newer real-world data. Its classification threshold should also be adjusted according to the business cost of missed delays versus false alarms.

### 4. Impact of Delivery Delays on Customer Satisfaction

**Business Objective:** Understand whether delayed deliveries are associated with lower customer satisfaction.

**Approach:**

Compared average and median customer ratings between on-time and delayed deliveries.

**Results**

| Metric | On-time Deliveries | Delayed Deliveries |
|---|---:|---:|
| Average Rating | 4.21 | 2.18 |
| Median Rating | 4 | 2 |

**Finding:**

Delayed deliveries receive substantially lower customer ratings.

The average rating decreases from 4.21 to 2.18, highlighting a strong relationship between delivery performance and customer satisfaction.

**Business Implication:** Reducing delivery delays could improve the overall customer experience and potentially support customer retention.

**Limitation:** Customer ratings indicate satisfaction, not actual customer retention. Other factors may also influence ratings.

---

## 💡 Business Recommendations

| Recommendation | Business Rationale |
|---|---|
| Introduce weather-based dispatch buffers | Stormy and rainy conditions have the highest delay rates. |
| Implement an early-warning system | Use the classification model to identify potentially delayed orders. |
| Prioritize high-risk deliveries | Review flagged orders before delays occur. |
| Improve delivery time estimation | Use dispatch-time features to generate more realistic delivery estimates. |
| Collect additional operational data | Route, traffic, and driver information could improve future analysis. |
| Monitor customer satisfaction | Track ratings alongside delivery performance to evaluate improvements. |

**Overall Takeaway:** Weather-aware planning and predictive monitoring are promising opportunities for improving logistics operations.

---

## 🗂️ Dataset and Data Cleaning

**Dataset Overview**

- Total Records: 25,000
- Total Columns: 15
- Missing Values: None
- Exact Duplicate Records: None

The dataset includes information about:

- Delivery partners
- Package types and weights
- Vehicle types
- Delivery modes
- Regions
- Weather conditions
- Delivery distance
- Actual and expected delivery times
- Delivery costs
- Customer ratings
- Delivery delay status

**Data Cleaning and Preparation**

1. **Datetime Conversion:** Converted `delivery_time_hours` and `expected_time_hours` from timestamp-like strings into usable hour values. The original values had been stored as integers and interpreted as nanoseconds, so the hour values were recovered from the nanosecond component.

2. **Outlier Investigation:** Identified delivery-time outliers using the IQR method. Retained 203 records with delivery times above 14 hours because they represented potentially meaningful late deliveries.

3. **Record Identification:** Created a row-level `record_id` because 500 `delivery_id` values were non-integers and some identifiers were repeated.

4. **Data Quality Checks:** Checked for missing values and exact duplicate records.

5. **Feature Preparation:** Prepared categorical and numerical dispatch-time features for machine learning.

6. **Leakage Prevention:** Excluded delivery outcome information from predictive model inputs.

---

## 🛠️ Technology Stack

| Technology | Application |
|---|---|
| Python | Data analysis and model development |
| pandas | Data manipulation and cleaning |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| SciPy | Statistical hypothesis testing |
| scikit-learn | Regression, classification, and model evaluation |
| Jupyter Notebook | Interactive analysis |
| Google Colab | Cloud-based notebook execution |

---

## 📁 Project Structure

```text
Why-Deliveries-Run-Late/
│
├── Logistics_Data_Analyst_Intern.ipynb
│   └── Complete analysis and machine learning workflow
│
├── Delivery_Logistics.csv
│   └── Dataset containing 25,000 delivery records
│
├── images/
│   └── Charts and visualizations used in the README
│
└── README.md
    └── Project documentation
```

---

## ⚠️ Limitations and Future Improvements

**Current Limitations**

- No route-level, traffic, or driver information is available.
- The strong distance-to-cost correlation (0.99) warrants further investigation into the dataset's structure and origin.
- Weather associations do not establish direct causation.
- The predictive models are baseline linear and logistic regression implementations.
- Model performance has not yet been validated on live operational data.

**Potential Future Improvements**

- Experiment with Random Forest and other tree-based models.
- Compare additional regression and classification algorithms.
- Perform cross-validation and hyperparameter tuning.
- Evaluate model performance across different weather conditions.
- Incorporate traffic, route, and driver-level information.
- Develop an interactive Power BI dashboard for operational monitoring.
- Evaluate prediction thresholds using the actual business costs of false positives and false negatives.

---

## 👨‍💻 Project Information

**Project:** Why Deliveries Run Late?

**Focus Areas:** Data Analytics | Exploratory Data Analysis | Statistical Analysis | Predictive Modeling | Business Insights

**Author:** [Naaef Khan](https://github.com/Naaefkhan)

**Repository:** [Why-Deliveries-Run-Late](https://github.com/Naaefkhan/Why-Deliveries-Run-Late)


---

*Turning delivery data into operational insights through data analytics and predictive modeling.*
