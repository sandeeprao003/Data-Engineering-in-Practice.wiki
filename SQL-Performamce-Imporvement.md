1: How to Improve performance: 

**Table Size**: Filter the records of your interest using Where Clause. Such as for time series, limiting for small window
- Run the intermediate steps of Exploratory analysis on smaller set and then remove the limitation and run your work across entire dataset
- Mode enforces a LIMIT clause by default 100 rows - use this in your analysis
- Limit cause DOESNOT work the same way with Aggregations.
- Ex: select count(*) from sample_table limit 100 -> would not do anything.
- If limit has to be used in aggregation, do it as a sub-query.  
- Select COUNT(*) 
       from (
             Select * from sample_table 
             LIMIT 100) SUB

**Making Join Less Complicated**
- if Possible aggregate the Left Table and use it for Joining with other table. The other table the joins with the Aggregated table

**EXplain **
Use EXPLAIN to check the cost of the Query -> use this measure to reduce the cost of the Query

    
**SUB-Query**
https://mode.com/sql-tutorial/sql-performance-tuning/ Str

**Window Function**
https://mode.com/sql-tutorial/sql-performance-tuning/

**String Function to Clean String**
https://mode.com/sql-tutorial/sql-string-functions-for-cleaning/

**Leet Code**
https://leetcode.com/problems/rising-temperature/?envType=study-plan-v2&envId=top-sql-50


# Reference 
https://s3.amazonaws.com/capitalbikeshare-data/index.html

