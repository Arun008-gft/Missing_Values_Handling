# Missing Values Detection and Handling Using Python Pandas

## 1. Project Overview
This project focuses on identifying and handling missing values in a real-world public dataset using Python and Pandas in Google Colab.

The Titanic Passenger Dataset is used to detect missing values in every column and apply suitable techniques to handle them.

## 2. Dataset Details
- **Dataset Name:** Titanic Passenger Dataset
- **Source:** GitHub Public Dataset Repository
- **Format:** CSV
- **Original Rows:** 891
- **Original Columns:** 12

**Dataset Link:**  
https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

### Dataset Columns
1. PassengerId
2. Survived
3. Pclass
4. Name
5. Sex
6. Age
7. SibSp
8. Parch
9. Ticket
10. Fare
11. Cabin
12. Embarked

## 3. Tools and Technologies
- Google Colab
- Python
- Pandas
- NumPy
- Matplotlib

## 4. Missing Values Before Cleaning

| Column | Missing Values |
|---|---:|
| Age | 177 |
| Cabin | 687 |
| Embarked | 2 |
| Other columns | 0 |

## 5. Missing Values Handling Methods

| Column | Method Applied | Reason |
|---|---|---|
| Age | Median filling | Median is suitable for numerical age data |
| Cabin | Left unchanged and flagged | A large number of values are missing |
| Embarked | Mode filling | Uses the most frequently occurring category |
| Other columns | No changes | No missing values found |

A new column named `Cabin_Missing` was created to identify records with missing cabin information.

## 6. Missing Values After Cleaning

| Column | Missing Values After Cleaning |
|---|---:|
| Age | 0 |
| Cabin | 687 |
| Embarked | 0 |
| Other columns | 0 |
| Cabin_Missing | 0 |

## 7. Before and After Comparison

| Description | Before Cleaning | After Cleaning |
|---|---:|---:|
| Total Rows | 891 | 891 |
| Total Columns | 12 | 13 |

No rows were deleted during the cleaning process.

## 8. Steps Applied
1. Imported Pandas, NumPy and Matplotlib libraries.
2. Loaded the Titanic CSV dataset.
3. Displayed the first five records using `df.head()`.
4. Checked dataset dimensions using `df.shape`.
5. Identified missing values in every column using `isnull().sum()`.
6. Filled missing Age values using the median.
7. Created a flag column for missing Cabin values.
8. Filled missing Embarked values using the mode.
9. Checked missing values after cleaning.
10. Compared before and after results.
11. Saved the cleaned dataset as `titanic_cleaned.csv`.

## 9. Why Filling Can Give Wrong Results

The Cabin column contains 687 missing values. Filling all missing cabin values with a fixed value such as C1 would create incorrect information because those passengers may not have stayed in cabin C1.

Therefore, missing cabin values were retained and flagged separately.

## 10. Output Files
- `Missing_Values_Handling.ipynb` – Google Colab notebook containing the Python code.
- `titanic_cleaned.csv` – Cleaned dataset.
- `README.md` – Project documentation.

## 11. Conclusion

Successfully identified missing values in the Titanic dataset and handled them using suitable techniques such as median filling, mode filling and missing-value flagging.

The original dataset contained 891 rows. After cleaning, all 891 rows were retained, and missing values in the Age and Embarked columns were handled successfully.

This project demonstrates the importance of data cleaning and proper missing-value handling in data analysis.

**Project Status:** Completed
