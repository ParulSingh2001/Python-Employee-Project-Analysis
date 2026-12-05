# Employee and Project Data Analysis | Python Capstone Project

## Project Overview
This project is based on employee and project data analysis using Python. It involves creating dataframes, handling missing values, combining datasets, calculating bonuses, updating employee designations, and analyzing project costs.

## Tools & Technologies
- Python
- Pandas
- NumPy
- Jupyter Notebook

## Dataset Overview
The project uses three datasets:

1. **Employee DataFrame:** Contains employee ID, name, gender, city, and age.
2. **Seniority Level DataFrame:** Contains employee IDs and their designation levels.
3. **Project DataFrame:** Contains employee IDs, project names, project costs, and project status.

**Dataset Size:**
- 5 employee records
- 5 seniority-level records
- 14 project records

## Tasks Performed

1. Created three Pandas DataFrames and saved them as CSV files.
2. Handled missing project cost values using a running average with a for loop.
3. Split employee names into First Name and Last Name columns.
4. Merged all three datasets into a single DataFrame named `Final`.
5. Calculated a 5% bonus on project cost for employees who completed their projects.
6. Demoted designation levels for employees with failed projects and removed records with designation levels above 4.
7. Added Mr. and Mrs. prefixes to first names and removed the gender column.
8. Promoted employees by one designation level if their age was greater than 29.
9. Calculated the total project cost for each employee and created a DataFrame named `TotalProjCost`.
10. Filtered employee records where the city name contains the letter "o".

## Key Python Concepts
- DataFrame Creation
- CSV File Handling
- Missing Value Treatment
- For Loops and IF Conditions
- String Manipulation
- DataFrame Merging
- Conditional Calculations
- Grouping and Aggregation
- Data Filtering

## Project Files
- **Jupyter Notebook (.ipynb):** Contains Python code, comments, and outputs for all tasks.
- **CSV Files (.csv):** Contains the employee, project, and seniority-level datasets.

## Project Objective
The objective of this capstone project is to demonstrate practical Python, NumPy, and Pandas skills through data cleaning, transformation, merging, and analysis of employee and project information.

**Project Type:** SkilloVilla Python Fundamentals Capstone Project
