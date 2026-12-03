POWER-BI-TASK_11
Automobile Data Analysis – Power BI
1. Project Title
Automobile Data Analysis using Power BI

2. Project Overview
This Power BI task uses the Automobile dataset to prepare and organize automobile-related data for analysis. The dataset is represented in the Power BI model by a table/query named Automobile_Clean.

3. Objective
The objective of this task is to import automobile data into Power BI, prepare the data for analysis, and organize the cleaned data in a Power BI model.

4. Tools Used
Microsoft Power BI Desktop
Power Query Editor
Power BI Data Model
5. Dataset
Dataset name: Automobile_data.csv

Power BI table/query name: Automobile_Clean

The source query shown in the task workflow reads a CSV file with comma-separated values and 26 columns.

6. Operations Performed in Power BI
6.1 Imported the CSV Dataset
Imported the automobile dataset from a CSV file into Power BI using Power Query.

6.2 Used Power Query Editor
Opened the dataset in Power Query Editor to prepare the data before using it in Power BI.

6.3 Promoted the First Row to Headers
Used the Use First Row as Headers / Promote Headers operation so that the column names were used as field headers instead of being treated as data.

6.4 Prepared the Cleaned Data Table
The Power BI model contains a table named Automobile_Clean, representing the automobile data prepared for analysis.

6.5 Loaded the Table into the Data Model
Loaded Automobile_Clean into the Power BI data model for use in further analysis.

6.6 Report Page Configuration
The PBIX file contains a report page named Page 1, configured with Fit to Page display settings.

6.7 Report Theme and Settings
The report uses the Power BI Fluent 2 theme. The report settings allow summarized data export and support filter/drill interactions and enhanced tooltips.

7. Power BI Concepts Practiced
Importing CSV data
Using Power Query Editor
Promoting the first row to column headers
Preparing a cleaned data table
Loading data into the Power BI model
Configuring report page display settings
Applying a Power BI theme
8. Screenshot
Screenshot 2026-12-03 120703
9. Conclusion
This task demonstrates the initial process of importing automobile data into Power BI and preparing it for analysis. The CSV dataset was brought into Power Query, its first row was promoted to headers, and the prepared data was represented in the model as Automobile_Clean. This provides a starting point for further automobile data analysis and visualization.

Note on Verification
The supplied PBIX currently exposes one model table, Automobile_Clean, and a report page named Page 1 with Fit to Page. No report visuals are present in the stored report definition, and the exact remaining Power Query Applied Steps are not available in the PBIX structure inspected here. Therefore, this README does not claim that charts, slicers, additional transformations, or relationships were completed. Check Transform data > Applied Steps in Power BI Desktop and add any additional operations you actually performed before submitting.
