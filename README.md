# Los Angeles Airbnb Data Warehouse & Ad-Hoc Analytics Project
### Project Overview

This project focuses on building a complete analytics pipeline using the Los Angeles Airbnb Listings dataset from Kaggle.
The end-to-end process includes:

###### Data ingestion

* Data cleaning & transformation (Python + Pandas)
* Building a PostgreSQL Data Warehouse
* Loading the cleaned dataset into PostgreSQL
* Running advanced SQL ad-hoc queries for insights
* Visual analytics through Looker Studio Dashboard

* This project showcases strong skills in data engineering, SQL analytics, and business intelligence.

###### Dataset Source

* Los Angeles Airbnb Listings — Kaggle
* The dataset contains 45,533 rows and 25 columns, including:

* Host & property info
* Geo-location
* Pricing
* Room type
* Availability
* Ratings & reviews
* Superhost status

* This dataset is ideal for analyzing short-term rental trends, pricing behavior, host performance, and neighborhood insights.

* 1. Data Cleaning & Preprocessing (Python)

Performed in Jupyter Notebook:

###### Steps Completed

* Loaded raw CSV with Pandas
* Handled missing values:
* Categorical - replaced with mode
* Numerical - replaced with mean
* Converted datatypes (price - numeric, booleans - True/False)
* Removed formatting symbols (e.g., $, ,)
* Verified final clean dataset shape: 45,533 rows × 25 columns

###### Tech Stack

* Python
* Pandas
* NumPy
* SQLAlchemy
* Jupyter Notebook

###### 2. PostgreSQL Data Warehouse

A data warehouse named airbnb_dw was created in PostgreSQL.

* Fact Table: fact_listings

Contains the complete cleaned dataset:

* Column	Description
* id	Listing ID
* host_id	Host ID
* latitude, longitude	Geo-coordinates
* price	Final cleaned pricing field
* availability_365	Days available per year
* review_scores_rating	Guest review score
* room_type	Entire home, private room, etc.
* neighbourhood_cleansed	LA neighborhood
...	and more
###### Data Loading

Loaded using:

df_clean.to_sql(
    "fact_listings",
    engine,
    if_exists="append",
    index=False,
    method="multi"
)


All 45,533 rows were inserted successfully.

######  3. Ad-Hoc SQL Analysis
* Dashboard with looker: https://lookerstudio.google.com/s/rZkOmPurMoo

Using SQL + Pandas to extract insights.

