
# Big Data Processing Using MapReduce (MRJob)

## Overview

This project explores Big Data processing and analytics
using the MapReduce programming paradigm and Python's
MRJob library.

The project analyzes the Data Science Job Salaries dataset
to identify salary trends across different job titles
and countries.

Two MapReduce programs were implemented to perform data
aggregation, calculate average salaries, and identify
the highest-paying job titles and countries.

## Project Objectives

- Implement MapReduce programs using Python and MRJob.
- Apply Mapper and Reducer functions to structured data.
- Calculate average salaries across different job titles.
- Calculate average salaries across different countries.
- Identify the highest-paying job title.
- Identify the country with the highest average salary.
- Explore distributed data processing concepts.
- Extract meaningful insights from salary data.

## Dataset

The project uses the Data Science Job Salaries dataset
to analyze salary information across different roles
and geographical locations.

The analysis focuses on:

- Job titles
- Countries
- Salary values

## Project Tasks

### Task 1: Average Salary by Job Title

Implemented a MapReduce program to calculate the average
salary associated with each job title.

#### Mapper

Extracts the job title and salary from each relevant
dataset record and emits key-value pairs:

(Job Title, Salary)

#### Reducer

Groups salary values by job title and calculates
the average salary for each role.

#### Output Analysis

Processes the generated output file to identify and
display the job title with the highest average salary.

### Task 2: Average Salary by Country

Implemented a second MapReduce program to analyze
average salaries across different countries.

#### Mapper

Extracts the country and salary from each relevant
dataset record and emits key-value pairs:

(Country, Salary)

#### Reducer

Groups salary values by country and calculates
the average salary for each country.

#### Output Analysis

Processes the generated output to identify the country
with the highest average salary in the dataset.

## MapReduce Workflow

1. Read the input salary dataset.
2. Extract relevant fields from each record.
3. Generate key-value pairs using the Mapper.
4. Group values associated with the same key.
5. Calculate average salaries using the Reducer.
6. Generate output files.
7. Identify the highest-paying job title and country.

## Key Features

- MapReduce implementation using MRJob
- Mapper and Reducer functions
- Key-value pair processing
- Structured data processing
- Data grouping and aggregation
- Average salary calculation
- Job title-based salary analysis
- Country-based salary analysis
- Identification of highest-paying roles and countries
- Output file processing

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| MRJob | MapReduce implementation |
| MapReduce | Data processing and aggregation paradigm |
| CSV | Structured dataset format |

## Key Concepts Applied

- Big Data Processing
- MapReduce Programming
- Distributed Computing Concepts
- Mapper and Reducer Functions
- Key-Value Pair Processing
- Data Aggregation
- Data Grouping
- Statistical Analysis
- Salary Data Analysis
- Structured Data Processing

## Project Outcomes

The project demonstrates how the MapReduce programming
paradigm can be applied to structured datasets for
data aggregation and analytical tasks.

The implemented programs calculate average salaries
by job title and country, allowing the identification
of the highest-paying categories within the dataset.

## Skills Developed

- Python Programming
- Big Data Analytics
- MapReduce Programming
- Data Processing
- Data Aggregation
- Data Analysis
- Distributed Computing Concepts
- Problem Solving

## Project Information

- University: German International University (GIU)
- Duration: April 2024
- Project Type: Academic Project
- Programming Language: Python
- Library: MRJob

## References

- MRJob Documentation
- https://mrjob.readthedocs.io/en/latest/

