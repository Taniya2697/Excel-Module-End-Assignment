# Excel-Module-End-Assignment

**Healthcare Data Analysis and Insights**

This Assignment mainly focuses on the areas :
1. Data Cleaning
2. Data Transformation
3. Data Exploration, Analysis and Visualization

The Project includes three tables for completing the Analysis and they are :
1. Customer Names
2. Medical Examinations
3. Hospitalization Details

**Data Cleaning**

1. Checked the number of missing values marked as "?" in each column of Medical Examination table and Hospitalization Details table using Filters and
   count the numbers manually
   There were 2 missing values in smoker column of Medical Examinations Table
   and 6 missing values in Customer Id column, 1 missing value in Hospital tier column, 1 missing value in State tier column and 2 missing values in State ID column
   of Hospitalization Details table
   
2. Filled the missing month values with Sep using Find and Replace method and filled the missing years by finding the average of year
   Average is found using AVERAGE() and Rounded the result value to its nearest integer using ROUND() function and filled the missing years with the corresponding     answer

3. Found the most frequently occuring values in Smoker, Hospital tier and city tier columns using COUNTIF() function and filled the columns based on the results
   Smoker column filled with "No"
   Hospital tier filled with "tier -2"
   City tier filled with "tier - 3"

4. Missing State IDs and Customer IDs filled with "Unknown" using find and replace method


   **Data Transformation**

1. Splitted the name column into Title, First name and Last name columns using different approaches like Text to column, CONCAT() function
   Last name is extracted using Text to column Method
   Title and First name is seperated using Text to column method
   Some First names extracted were having middle names appeared in next column, so combined the first name and middle name together using CONCAT function
   Results of concat function applied are taken a copy and pasted as value in other column, so while deleting the unwanted columns it does not affect the results.
   Atlast Rearranged the columns based on the requirements.

2. In NumberofMajorSurgeries column of Medical Examinations table, The non numerical value "No major surgery" is replaced with 0 using find and replace method.

3. Checked inconsistencies in Heart Issues and Smoker columns
   Inconsistency found was in the word "yes" and converted it into "Yes" using Find and replace method

4. Created a new column named "Weight Status" and categorized the BMI values into Underweight, Normal Weight, Overweight and Obesity by applying IFS function
   =IFS(B2<18.5,"Underweight",B2<25,"Normal Weight",B2<=30,"Overweight",B2>=30,"Obesity")

5. Created a new column named "Diabetes Status" and Categorized the HBA1C values into Normal, Prediabetes and Diabetes based on the ranges mentioned and categorized
   them by applying IFS function
   =IFS(C2<5.7,"Normal",C2<6.5,"Prediabetes",C2>=6.5,"Diabetes")

6. Created a column named "Date Of Birth" and filled the values by combining date, month and year values using TEXTJOIN Function

7. Created a column named "Age" and calculated the Age values using Date of Birth and date of collection of dataset (08-Jun-2023)
   Age calculated using DATEDIF()
   =DATEDIF(J2,"08-Jun-2023","Y")

8. Formatted Charges column to currency format($).


  **Data Exploration, Analysis And Visualization**

1. Created a new worksheet named healthcare and combined all the mentioned columns using Vlookup function
2. Created Pivot tables and pivot charts for the asked questions
3. Created Dashboard by adding all the created charts, slicers and KPIs

   
  
   
   
   

