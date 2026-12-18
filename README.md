## 1. Introduction

OTT (Over-The-Top) streaming platforms have become a popular way of watching movies, web series, and television shows through the internet. Platforms such as Netflix, Amazon Prime Video, and Disney+ Hotstar provide entertainment across different devices.

This project, **OTT Streaming Viewership Analysis**, focuses on analysing user viewing behaviour, subscription fees, preferred genres, and the number of episodes watched using Python. The analysis is performed with the help of the Pandas, Matplotlib, and Seaborn libraries.

## 2. Objectives of the Project

1. To analyse the viewing habits of OTT platform users.
2. To compare watching time across different devices.
3. To identify the average monthly subscription fee for different genres.
4. To study the relationship between monthly fees and watching hours.
5. To understand the distribution of episodes watched by users.

## 3. Dataset Description

The dataset named **Subhajit_Basu.xlsx** contains 2,000 records and 8 columns related to OTT streaming activities.

The dataset includes the following information:

- User_ID – Unique identification of users.
- Month – Month of streaming activity.
- Genre – Type of entertainment content.
- Device – Device used for watching content.
- Language – Language of the content.
- Episodes_Watched – Number of episodes watched.
- Watch_Time_Hrs – Total watching time in hours.
- Monthly_Fee – Monthly subscription fee paid by users.

## 4. Tools and Technologies Used

- Python – Programming language.
- Pandas – For loading, organising, and cleaning data.
- Matplotlib – For creating graphs and visualisations.
- Seaborn – For statistical data visualisation.
- Jupyter Notebook / Google Colab – For executing Python code.

## 5. Data Cleaning

Before performing the analysis, the dataset is cleaned using Pandas.

The cleaning process includes:
- Identifying and handling missing or null values.
- Removing duplicate records.
- Checking data types and ensuring proper formatting.
- Preparing the cleaned dataset for accurate analysis.

## 6. Data Visualisation

Four different graphs are created to understand the OTT streaming data:

**Graph 1: Box Plot – Device vs Watch Time**

A box plot is used to compare the distribution of watching hours across different devices, such as TVs and tablets.

**Graph 2: Bar Plot – Genre vs Average Monthly Fee**

A bar graph is created to compare the average monthly subscription fee for different content genres.

**Graph 3: Scatter Plot – Monthly Fee vs Watch Time**

A scatter plot is used to examine the relationship between the monthly subscription fee and the total watching hours.

**Graph 4: Histogram – Episodes Watched**

A histogram is used to show the distribution and frequency of episodes watched by OTT users.

## 7. Expected Outcome

The project helps us understand user preferences, device usage, subscription patterns, and viewing behaviour. The graphs make it easier to identify patterns and relationships within the dataset.

## 8. Conclusion

The OTT Streaming Viewership Analysis project demonstrates how Python can be used to analyse real-world data. By cleaning the dataset and creating different visualisations, we can understand customer viewing habits and subscription patterns. This analysis can help OTT platforms improve their services, understand user preferences, and make better business decisions.
