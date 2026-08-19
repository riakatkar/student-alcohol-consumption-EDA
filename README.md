# Student Alcohol Consumption Analysis

## Project Overview

This project is an Exploratory Data Analysis (EDA) of student alcohol consumption patterns.

I worked with two datasets:

* Student Math dataset
* Student Portuguese dataset

The main purpose of the project is to understand student alcohol consumption and explore how it is related to factors such as age, gender, going out with friends, family relationships, study habits, and academic performance.

The analysis also compares the patterns between Math and Portuguese students.

## Objectives

The main objectives of this project are:

* Understand the datasets and their variables
* Check and clean the data before analysis
* Analyze the distribution of student characteristics
* Understand workday and weekend alcohol consumption
* Compare alcohol consumption between male and female students
* Study the relationship between going out and alcohol consumption
* Explore the relationship between alcohol consumption and academic performance
* Compare the findings between Math and Portuguese students

## Dataset

The datasets contain information about secondary school students studying Math and Portuguese.

Some of the important variables used in the analysis are:

| Variable    | Description                                       |
| ----------- | ------------------------------------------------- |
| `age`       | Student's age                                     |
| `sex`       | Student's sex                                     |
| `goout`     | Frequency of going out with friends               |
| `famrel`    | Quality of family relationships                   |
| `Dalc`      | Workday alcohol consumption                       |
| `Walc`      | Weekend alcohol consumption                       |
| `G1`        | First-period grade                                |
| `G2`        | Second-period grade                               |
| `G3`        | Final grade                                       |
| `failures`  | Number of past class failures                     |
| `studytime` | Weekly study time                                 |
| `absences`  | Number of school absences                         |
| `romantic`  | Whether the student is in a romantic relationship |

`Dalc` and `Walc` are measured from 1 (very low) to 5 (very high), while `G3` represents the final grade from 0 to 20.

## Tools Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Jupyter Notebook

## Analysis Performed

### Data Understanding

I first explored the datasets to understand their structure, columns, data types, and basic statistics.

### Data Preprocessing

The data was checked for:

* Missing values
* Duplicate records
* Outliers
* Data inconsistencies
* Common students between the two datasets

Outliers were reviewed during the analysis. They were not automatically removed because they represented actual observations in the dataset.

### Univariate Analysis

I analyzed individual variables to understand their basic patterns and distributions.

Some of the variables included:

* Age
* Sex
* Dalc
* Walc
* Goout
* Family relationship quality
* Final grade

### Bivariate Analysis

I then looked at relationships between different variables, including:

* Sex and weekend alcohol consumption
* Going out and weekend alcohol consumption
* Alcohol consumption and final grade

### Multivariate Analysis

Multiple variables were also considered together to understand broader patterns involving alcohol consumption, social behavior, study habits, and academic performance.

## Key Findings

Some of the main findings from the analysis were:

* Most students reported low alcohol consumption during workdays.
* Weekend alcohol consumption was generally higher than workday consumption.
* Male students showed higher weekend alcohol consumption than female students in the analyzed datasets.
* Students who reported going out more frequently generally showed higher weekend alcohol consumption.
* The relationship between alcohol consumption and academic performance was different between the Math and Portuguese datasets.
* Previous grades (`G1` and `G2`) showed a strong relationship with the final grade (`G3`).
* Students with more past failures generally had lower final grades.

## Important Note About the Findings

This project is based on Exploratory Data Analysis, so the results show patterns and relationships in the data.

They do not prove that one variable causes another.

For example, students who go out more often also tend to have higher weekend alcohol consumption, but this does not mean that going out directly causes students to drink more.

Further statistical testing would be needed to study causation.

## Limitations

* The data is based on student survey responses.
* Alcohol consumption is self-reported, so some responses may not be completely accurate.
* The analysis shows relationships but does not prove causation.
* The results are based only on the available Math and Portuguese student datasets.
* The findings should not automatically be generalized to all students.

## Project Structure

```text
student-alcohol-consumption-EDA/
│
├── README.md
├── Student_Alcohol_Consumption_EDA.ipynb
├── student-mat.csv
└── student-por.csv
```

## How to Run the Project

1. Download or clone this repository.
2. Open `Student_Alcohol_Consumption_EDA.ipynb` in Jupyter Notebook or JupyterLab.
3. Install the required Python libraries if needed.
4. Keep the datasets in the same folder as the notebook.
5. Run the notebook cells in order.

## Conclusion

Overall, the analysis helped me understand the alcohol consumption patterns of students and how they are related to social and academic factors.

Weekend alcohol consumption was generally higher than workday consumption, and students who went out more frequently tended to report higher weekend alcohol consumption.

The analysis also showed differences between Math and Portuguese students, especially when looking at alcohol consumption and academic performance.

The project helped me practice the complete EDA process, from understanding and cleaning the data to creating visualizations and explaining the findings.

## Dataset Information

The project uses the `student-mat.csv` and `student-por.csv` datasets provided for the Student Alcohol Consumption EDA project.

The datasets contain information about students' academic performance, social behavior, family background, and alcohol consumption.

## Author

**Ria**

Data Analytics / Data Science Learner
