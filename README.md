&#x20;**Task 1: Data Cleaning and Preprocessing**



&#x20;**Project Overview**

This project focuses on cleaning and preprocessing the Customer Personality Analysis dataset using Python and Pandas.



The objective was to improve data quality by handling missing values, checking duplicate records, inspecting inconsistent categories, converting date formats, and investigating unusual values.



&#x20;**Tools Used**

* Python
* Google Colab
* Pandas
* Kaggle Customer Personality Analysis Dataset



&#x20;**Data Cleaning Steps**



1\. Loaded the original dataset using Pandas.

2\. Inspected the dataset structure, columns, and data types.

3\. Identified 24 missing values in the Income column.

4\. Replaced missing Income values using the median (51,381.5).

5\. Checked for duplicate records. No duplicates were found.

6\. Inspected Education and Marital\_Status categories.

7\. Checked for unwanted spaces in Marital\_Status.

8\. Converted Dt\_Customer from text into datetime format.

9\. Identified three suspicious Year\_Birth records.

10\. Investigated unusually high Income values and flagged potential outliers.

11\. Removed two constant columns: Z\_CostContact and Z\_Revenue.



**Final Dataset**

* Original dataset: 2,240 rows and 29 columns.
* Final dataset: 2,240 rows and 27 columns.
* Missing values: 0.
* Duplicate records: 0.



**Project Files**

\- `Data\_Cleaning\_Task\_1.ipynb` – Python code and cleaning process.

\- `cleaned\_dataset.csv` – Final cleaned dataset.

\- `README.md` – Project documentation.



&#x20;**Conclusion**

The dataset was successfully cleaned and prepared for further analysis. Missing values were handled, dates were converted into the correct format, and unusual records were investigated without unnecessarily removing customer information.

