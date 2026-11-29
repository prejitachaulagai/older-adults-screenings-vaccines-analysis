# Screenings and Vaccines for Older Adults: Random Forest and Big Data Analytics

Big Data coursework project (BSc (Hons) Computer Science, Herald College Kathmandu, University of Wolverhampton).

**Authors:** Prejita Chaulagai and Ishma Rai

## Overview
We analysed the CDC BRFSS "Alzheimer's Disease and Healthy Aging" dataset (about 250,937 rows, 2015-2021) with Hadoop HDFS and PySpark, then trained a Random Forest classifier to predict outcomes for the "Screenings and Vaccines" class.

## Tech stack
- Hadoop HDFS for storing the dataset
- Apache Spark / PySpark (DataFrame API and Spark SQL) for exploration and aggregation
- Google Colab for data cleaning, modelling and plots
- Random Forest Classifier (80/20 train/test split)

## What was done
1. Loaded `health.csv` into HDFS and read it into a Spark DataFrame.
2. Explored the data with Spark SQL and DataFrame aggregations (counts per class, sums, averages, variance and standard deviation of `Data_Value`, grouping by location and year).
3. Cleaned the data: filled missing `Data_Value` with the mean and dropped rows with null `Stratification1`.
4. Encoded categorical features (`Data_Value_Type`, `Question`, `Topic`, `Stratification1`).
5. Trained and evaluated a Random Forest on the "Screenings and Vaccines" class, and compared it with the other classes.

## Results (Screenings and Vaccines)
| Metric | Value |
|---|---|
| Accuracy | 0.703 |
| Precision | 0.718 |
| Recall | 0.703 |
| F1 score | 0.699 |

Confusion matrix: 2,791 true negatives, 579 false positives, 1,445 false negatives, 2,010 true positives. `Data_Value` was the most important feature.

Accuracy on the other classes was lower: Caregiving 0.56, Mental Health 0.676, Nutrition/Physical Activity/Obesity 0.5745, Smoking and Alcohol Use 0.645, Cognitive Decline 0.5813.

## Limitations
- Predictions skew towards class 0 (label imbalance).
- Missing values were mean-filled, which can bias results.
- Moderate accuracy overall; the model is a coursework baseline, not a clinical tool.

## Contents
- `docs/Report.pdf`: full project report
- `docs/Aggregation_Pipeline.pdf`: HDFS and PySpark command walkthrough with screenshots

The Colab notebook is not included in this repository; this repo contains documentation only.

## Data source
CDC Behavioral Risk Factor Surveillance System: https://www.cdc.gov/brfss/. The dataset is not included here because of its size.
