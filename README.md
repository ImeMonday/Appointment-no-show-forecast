Appointment No-Show Forecasting (Python Project)

This project predicts daily appointment no-show risk and forecasts future appointment volume using Python. The entire workflow was completed in Google Colab using a synthetic healthcare dataset created, processed, analyzed, modeled, and exported directly in Python.

Project Overview

This project covers the full end-to-end workflow:

Creating a synthetic healthcare appointment dataset with features such as age, gender, appointment date, SMS reminders, waiting days, and no-show behavior.

Cleaning and preprocessing the dataset, handling missing values, formatting dates, encoding variables, and preparing model inputs.

Exploratory data analysis to understand patterns behind no-shows, seasonal trends, and patient behavior.

Machine learning modeling to predict appointment no-shows using logistic regression.

Forecasting the next 30 days of appointment volume using ARIMA time-series modeling.

Generating final forecast tables with confidence intervals.

Exporting all final DataFrames to CSV for reports, dashboards, or future analysis.

What the Code Does

Data Creation and Preparation

Generates a full synthetic appointment dataset.

Converts to proper formats and fixes inconsistencies.

Creates new fields such as day of week, waiting time categories, and encoded variables.

Exploratory Data Analysis

Visualizes distributions, trends, and correlations.

Identifies patterns that influence no-shows.

Machine Learning Model

Trains a logistic regression model to predict no-show probability.

Evaluates accuracy and interprets key factors affecting outcomes.

Forecasting Model

Aggregates appointments per day.

Fits an ARIMA model for daily volume forecasting.

Produces a 30-day future appointment forecast.

Generates upper and lower confidence intervals.

Exports

Cleaned dataset

Model-ready dataset

No-show predictions

Final 30-day forecast with confidence intervals

Notes

The dataset is synthetic, created entirely for learning, demonstration, and portfolio purposes.
