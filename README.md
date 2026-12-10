# Gym Workout and Attendance Analysis

## 1. Project Overview

This project analyses gym attendance and workout activities using Databricks.

The goal is to explore workout types, calories burned, workout duration, and membership attendance.

## 2. Dataset

- Dataset: Daily Gym Attendance and Workout Activity Data
- File: `daily_gym_attendance_workout_data.csv`
- Source: Kaggle
- Records: 2,600
- Columns: 10
- source link- https://www.kaggle.com/datasets/jayjoshi37/daily-gym-attendance-and-workout-activity-data?utm_source=chatgpt.com

## 3. Technologies Used

- Databricks
- PySpark
- Spark SQL
- Delta Tables
- Databricks Dashboard

## 4. Data Ingestion

The Kaggle CSV dataset was uploaded to Databricks and loaded using PySpark.

## 5. Data Cleaning

The dataset was checked for:
- Missing values
- Duplicate records
- Invalid age values
- Invalid workout duration
- Invalid calories burned

All 2,600 records passed the selected cleaning checks.

## 6. Data Storage

The cleaned dataset was saved as a Delta table named `gym_cleaned`.

## 7. SQL Analysis

Three SQL analyses were performed:

1. Attendance records by membership type.
2. Average workout duration by workout type.
3. Average calories burned by workout type.

## 8. PySpark Analysis

PySpark was used to group workout records and calculate average calories burned and total sessions.

## 9. Dashboard

The Databricks dashboard contains two charts:

- Average Calories Burned by Workout Type.
- Gym Attendance by Membership Type.
- https://dbc-09db08d4-9d19.cloud.databricks.com/dashboardsv3/01f1f12bdbbd15409fb7941ad4ba349e/published?o=7474649332481011

It includes filters for workout type, gender, and membership type.

## 10. Conclusion

This project demonstrates a data analytics workflow using Databricks, from CSV ingestion and cleaning to Delta storage, SQL analysis, PySpark analysis, and dashboard visualization.

## 11. Limitations

The dataset contains 2,600 records. The results describe this dataset and should not automatically be interpreted as real-world gym behaviour.

## Dashboard Screenshots

### Average Calories Burned by Workout Type
![Average Calories](Average%20Calories%20Burned%20by%20Workout%20Type.png)

### Gym Attendance by Membership Type
![Gym Attendance](Gym%20Attendance%20by%20Membership%20Type.png)
