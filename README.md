# Bellabeat: Smart Device Usage Analysis

## 1. Project Overview

This project explores smart device usage patterns using Fitbit fitness tracker data to identify behavioral trends in physical activity, sleep, and daily routines.

The analysis follows the Bellabeat business case, *How Can a Wellness Technology Company Play It Smart?*, and aims to translate user behavior insights into actionable marketing recommendations.

The project covers data cleaning, integration, feature engineering, exploratory data analysis (EDA), and business interpretation using Python.

## 2. Business Problem

Bellabeat is a wellness technology company that develops smart products designed to help individuals monitor their health and improve their lifestyles.

As the wearable technology market continues to evolve, understanding how consumers interact with fitness tracking devices can help Bellabeat make more informed marketing decisions.

**Business Task:**

Analyze smart device usage data to identify behavioral trends and understand how consumers engage with fitness tracking technology. Use these findings to provide recommendations for Bellabeat's marketing strategy.

**Key Questions:**

- What are the general patterns in users' daily physical activity?
- How do users' sleep duration and sleep efficiency vary?
- Is there an observable relationship between physical activity and sleep?
- At what times of the day are users most and least active?
- How can these behavioral patterns inform Bellabeat's marketing and user engagement strategies?

## 3. Dataset

**Source:** [Fitbit Fitness Tracker Data – Kaggle](https://www.kaggle.com/datasets/arashnic/fitbit)

The dataset contains fitness tracker records from users who consented to share their personal tracker data. Two reporting periods were used:

- March 12 – April 11, 2016
- April 12 – May 12, 2016

Three datasets were selected for this analysis:

| Dataset | Key Variables | Purpose |
|---|---|---|
| Daily Activity | TotalSteps, TotalDistance, Calories, activity minutes | Examine daily movement and activity levels |
| Sleep | TotalSleepRecords, TotalMinutesAsleep, TotalTimeInBed | Analyze sleep duration and sleep efficiency |
| Hourly Activity | StepTotal, Calories, ActivityHour | Identify activity patterns throughout the day |

**Final Dataset Summary**

| Dataset | Records | Participants |
|---|---:|---:|
| Daily Activity | 1,373 | 35 |
| Sleep | 410 | 24 |
| Hourly Activity | 46,008 | 35 |

*Note: Participant counts vary across datasets because not all users have records in every data category.*

The original raw data is not included in this repository. Please download it from Kaggle and place the extracted files in the `data/raw/` directory before running the notebooks.

## 4. Tools & Technologies

- **Python:** Main programming language.
- **Pandas:** Data manipulation, cleaning, and integration.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualization.
- **Jupyter Notebook:** Interactive data analysis and documentation.
- **Git & GitHub:** Version control and project publishing.

## 5. Data Processing

Data preparation was performed in `bellabeat_data_cleaning.ipynb`.

The main steps included:

**1. Data Loading and Initial Assessment**
- Loaded the selected CSV files from both reporting periods.
- Examined dataset dimensions, columns, data types, and participant counts.

**2. Data Quality Assessment**
- Checked missing values and duplicate observations.
- Examined invalid and zero-value records.
- Assessed data consistency and potential outliers.

**3. Data Cleaning and Integration**
- Integrated the two reporting periods.
- Investigated overlapping records at the reporting boundary.
- Removed duplicate sleep observations.
- Combined hourly step and calorie records using participant IDs and timestamps.

**4. Feature Engineering**

Additional variables were created to support the analysis:

- `TotalActiveMinutes`: Combined Very Active, Fairly Active, and Lightly Active minutes.
- `ActivityLevel`: Categorized daily activity based on total step counts.
- `SleepEfficiency`: Calculated as the percentage of time in bed spent asleep.
- `MinutesAwakeInBed`: Difference between total time in bed and total minutes asleep.
- `DayOfWeek`, `Hour`, and `TimeOfDay`: Extracted from activity dates and timestamps.

**5. Outlier Assessment**

The Interquartile Range (IQR) method was used to identify potential outliers. Unusual observations were retained when they appeared logically valid, rather than being automatically removed.

The cleaned datasets were exported as CSV files for subsequent analysis.

## 6. Exploratory Data Analysis

EDA was performed in `bellabeat_eda.ipynb`, focusing on four main areas.

**6.1. Daily Activity Analysis**

- Descriptive statistics of daily steps, distance, calories, and activity duration.
- Distribution of activity levels.
- Daily activity patterns across weekdays.
- Relationships between physical activity and calories burned.

**6.2. Sleep Pattern Analysis**

- Distribution of sleep duration and sleep efficiency.
- Relationship between time spent in bed and actual sleep duration.
- Sleep patterns across different weekdays.

**6.3. Relationship Between Physical Activity and Sleep**

- Correlation analysis between daily activity and sleep metrics.
- Relationships between daily steps, sleep duration, and sleep efficiency.
- Comparison of sleep outcomes across activity levels.

**6.4. Hourly Activity Analysis**

- Average hourly steps and calories burned.
- Activity patterns across different periods of the day.
- Hourly activity variations across weekdays.
- Heatmap analysis of activity intensity by hour and day.

## 7. Key Findings

**Daily Physical Activity**
- Users recorded an average of **7,377 daily steps** and approximately **2,295 calories burned**.
- Sedentary time averaged approximately **1,001 minutes per day**.
- Saturday had the highest average daily steps (7,752), while Sunday had the lowest (6,607).
- Lightly active minutes accounted for the largest share of recorded active time.

**Sleep Behaviors**
- Average sleep duration was approximately **6.99 hours** per recorded sleep observation.
- Average sleep efficiency reached **91.65%**.
- Sunday recorded the longest average sleep duration (7.55 hours), while Thursday recorded the shortest (6.69 hours).

**Physical Activity and Sleep**
- Daily steps had weak negative correlations with sleep duration (r = -0.19) and sleep efficiency (r = -0.11).
- Sedentary minutes had a moderate negative correlation with sleep duration (r = -0.601).
- The Somewhat Active group recorded the highest average sleep efficiency (92.85%), while the Active group recorded the lowest (90.22%).

**Hourly Activity Patterns**
- Afternoon had the highest average hourly steps (484.26).
- The highest average hourly step count occurred around 7 PM (554.89).
- Saturday recorded the highest average hourly steps (315.58), while Sunday recorded the lowest (281.84).

These findings describe patterns in the available observations and should not be interpreted as causal relationships or representative estimates for all consumers.

## 8. Marketing Recommendations

Based on the observed behavioral patterns, four potential marketing opportunities are proposed.

**1. Encourage Consistent Physical Activity**

Promote movement throughout the day through personalized reminders, weekly step challenges, and short walking-break campaigns. Weekend engagement initiatives could particularly focus on encouraging activity on Sundays.

**2. Promote Sleep Tracking and Wellness Awareness**

Strengthen communication around sleep tracking features through educational content, personalized sleep reports, and weekly progress summaries.

**3. Leverage Time-Based Personalization**

Use activity patterns to inform the timing of app notifications and engagement campaigns. Personalized reminders could be scheduled around individual users' less active periods rather than relying on generic notification schedules.

**4. Strengthen Weekend Engagement**

Introduce weekend wellness challenges, Sunday activity goals, and progress-tracking campaigns to encourage more consistent engagement throughout the week.

## 9. Limitations

- **Sample Size:** The selected datasets contain 35 unique participants in Daily Activity and Hourly Activity, and 24 in Sleep. The sample is relatively small.
- **Representativeness:** The available demographic information is insufficient to determine whether the participants represent Bellabeat's target customers, particularly women.
- **Outdated Data:** The observations were collected in 2016 and may not reflect current consumer behavior or wearable technology usage.
- **Incomplete Data Coverage:** Not all participants have records across every dataset, particularly sleep observations.
- **Observational Data:** Correlations indicate associations, not causation. The analysis cannot establish that physical activity directly causes changes in sleep behavior.
- **Unequal Observation Coverage:** Participants may contribute different numbers of records, which can affect aggregated averages.

Therefore, the findings should be treated as exploratory insights. Further research using a larger and more representative sample of Bellabeat users would be needed to validate these patterns.

## 10. How to Run the Project

### Prerequisites

- Python 3.9 or later
- Jupyter Notebook
- Git (optional, for version control)

### 10.1. Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/bellabeat-marketing-analytics.git
cd bellabeat-marketing-analytics
```

### 10.2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 10.3. Download the Dataset

Download the Fitbit Fitness Tracker Data from Kaggle:

https://www.kaggle.com/datasets/arashnic/fitbit

Extract the two reporting-period folders into:

```text
data/raw/
```

The folder structure should follow the original dataset organization so that the data-loading code can locate the CSV files.

### 10.4. Run the Data Cleaning Notebook

Open Jupyter Notebook:

```bash
jupyter notebook
```

Navigate to `notebooks/bellabeat_data_cleaning.ipynb` and run all cells.

This notebook generates the cleaned CSV files in:

```text
data/processed/
```

### 10.5. Run the EDA Notebook

Open `notebooks/bellabeat_eda.ipynb` and run all cells.

The notebook loads the cleaned datasets and performs exploratory analysis and visualization.

### 10.6. Explore the Results

Review the notebook outputs and exported visualizations in the `visualizations/` directory.

---

**Project Focus:** Marketing Analytics | Data Cleaning | Exploratory Data Analysis | Python | Data Visualization
