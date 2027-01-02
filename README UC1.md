Readme

# Kirim Cepat Logistics — On-Time Delivery Performance Analysis

## Overview
Kirim Cepat is a last-mile delivery startup experiencing a drop in its on-time delivery rate in one operating city over the last quarter. Management needs a defensible, data-driven read to determine whether this decline represents a real structural shift or normal weekly noise** before committing budget to operational interventions (such as switching courier partners or adding fleet capacity).

This repository contains the end-to-end data science workflow—from decision framing and raw data validation to exploratory data analysis (EDA) and statistical inference—implemented in a reproducible Python notebook.

---

## Project Scope & Deliverables
1. Decision Brief:Defines the decision owner, primary target metric, and the asymmetric cost of error.
2. Data Design & Validation: Audits the dataset grain, primary keys, and every column of the raw operational export, documenting row counts before and after cleaning.
3. Reproducible EDA: Computes descriptive statistics and visualizes delivery-time distributions by courier, by city, and across weekly trends.
4. Inferential Analysis: Conducts a hypothesis test of delivery times across courier partners (or a control-chart monitoring read), reporting effect sizes, confidence intervals/control limits, and practical interpretation in minutes or percentage points.

### Key Analytical Definitions
Because the operational export is uncleaned, the notebook explicitly defines and consistently applies three rules throughout the analysis:
* What qualifies a delivery as "on time"
* How orders without a delivery scan (blank `actual_time`) are handled.
* How each order is assigned to a week.

---

## Dataset
File: `kirim_cepat_delivery_events.csv` (synthetic data)
Size: 27,387 rows
Timeframe:1 June – 30 August 2026 (13 weeks), timestamps in WIB
Link download : https://drive.google.com/file/d/1HTonbg2vpr0LnBQVKGySeXBVfVnfCTQf/view?usp=drive_link

---

## Repository Structure

[Case_Study_1]_Kirim_Cepat_Logistics_Iskans.ipynb   # Main analysis notebook
kirim_cepat_delivery_events.csv                     # Raw synthetic dataset
README_UC1.md                                           # Project documentation

## How to Run

### 1. Prerequisites
a. Download [Case_Study_1]_Kirim_Cepat_Logistics_Iskans.ipynb to your local notebook
b. Download kirim_cepat_delivery_events.csv  to your local notebook
c. Read README_UC1.md
d. Upload kirim_cepat_delivery_events.csv to your google drive
e. Ensure the google colab has permission access to your google drive

### 2. Launch and Execute the Notebook
a. Open google colab: https://colab.research.google.com/
b. Upload Notebook [Case_Study_1]_Kirim_Cepat_Logistics_Iskans.ipynb
C. Update the file path to match your Drive folder location for kirim_cepat_delivery_events.csv