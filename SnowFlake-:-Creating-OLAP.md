
# What are OLAP Cubes? 
* Before the Advent of Cloud Data Warehouse, OLAP was dependent on OLAP Cubes. 
* Traditional OLAP Cubes serves as multidimensional staging platform into organized structure for more efficient analysis.
* They are grouped by Business Function -> to easily find answers to Business Questions
* OLAP Cubes were developed one or more layer atop of a single two-dimensional table.
* For ex: Sales data analysis make use of OLAP cube that includes SIX data dimensions: Sales person, region, dollar amount sold, product type, month and year. Prior to the advent of the modern cloud data warehouse, data analysts custom-created OLAP cubes to process and analyze the specific data layers needed to support the inquiry at hand

# OLAP Cubes in Modern Cloud Data Warehouse
* CDW don't requires OLAP Cubes as it can handle large data with its massive compute power. 
* However one can continue to run OLAP query with in CDW such as Snowflake

# 4 Primary STEPS Involved in OLAP
Steps involves: Data Extraction and loading into CDW or Data lake -> Preparing the Data -> Building the Cube if need -> Accessing the Data for Analysis

1. Data Extraction : Extract and load into Unified Storage System
1. Data Preparation : The Preparation step involves
  -  Integrating, Cleaning, De-duplicating, Restructuring, Filtering, Aggregating and Joining if needed
  - To ensure Data Quality, extracted data must be Transformed, Tested and Documented.
3. Building Cubes : If necessary the DE will create Cubes for data analysis , Model and deploy them to dedicated server
4. Accessing Data : Data available for the Query used in BI Dashboards


# Snowflake: Columnar-based and Horizontally Partitioned
That mean row of data is stored in same micro-partition 

![image](https://github.com/sandeeprao003/Data-Engineering-in-Practice/assets/7313410/c7d236cd-e4aa-4d99-8660-cb9d99295a9b)
https://community.snowflake.com/s/article/understanding-micro-partitions-and-data-clustering


## What is Columnar database? https://www.techtarget.com/searchdatamanagement/definition/columnar-database
- Data is stored in columns instead of ROWS. This is efficient in read / Write of Data. Query works faster.
- Due to its columnar structure, it can store more data in small space and only the column that need to be used are retrieved .
- The data is stored in record order
- 

# Performance Turing in OLAP Queries
https://activeviam.com/olap-performance-tuning-tips/