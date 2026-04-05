#🏏 IPL Data Analysis Using Python

## Project Overview

This project focuses on analyzing Indian Premier League (IPL) cricket data using Python.
The goal is to extract meaningful insights from the dataset using data analysis and visualization techniques.

-------------------------------------------------------------------------------------

## Objectives

* Analyze IPL match data
* Identify teams with the highest number of wins
* Examine the number of matches played per season
* Find top 10 batsmen based on total runs
* Identify players with the most Player of the Match awards

-------------------------------------------------------------------------------------

## Tools & Technologies Used

* Python
* Pandas
* Matplotlib
* Jupyter Notebook
* Anaconda

-------------------------------------------------------------------------------------

## Dataset Description

The project uses two datasets:

* **matches.csv** → Contains match-level information such as teams, season, winner, and player of the match
* **deliveries.csv** → Contains ball-by-ball data including batsman runs and match details

-------------------------------------------------------------------------------------

## Analysis Performed

### 1. Total Matches Won by Each Team

* Calculated using winner column
* Visualized using bar chart

### 2. Number of Matches Per Season

* Grouped by season
* Shows trend of matches over years

### 3. Top 10 Batsmen by Total Runs

* Aggregated runs using deliveries dataset
* Identified highest run scorers

### 4. Player of the Match Analysis

* Counted awards using player_of_match column
* Identified most impactful players

-------------------------------------------------------------------------------------

## Results & Insights

* Certain teams consistently dominate IPL match wins
* Number of matches per season varies slightly
* Some batsmen consistently rank among top performers
* A few players frequently win Player of the Match awards

-------------------------------------------------------------------------------------

## How to Run the Project

1. Open the project in Jupyter Notebook
2. Run all cells sequentially
3. View tables and graphs generated

-------------------------------------------------------------------------------------

## Project Structure


IPL_Data_Analysis_Project
│
├── IPL_Data_Analysis.ipynb
├── IPL_Data_Analysis.html
├── matches.csv
├── deliveries.csv
└── README.md


-------------------------------------------------------------------------------------

## Future Scope

* Apply machine learning to predict match outcomes
* Perform deeper player performance analysis
* Use larger real-time datasets with PySpark

-------------------------------------------------------------------------------------

## Acknowledgement

This project is created as part of a Big Data Analytics academic mini project.
