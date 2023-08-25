# 1: ETL Testing with Isolated Dev/Test Environments using LakeFS

## Create Dev/Test Data Environments with lakeFS
* Need to test Data Pipeline in Production kind of setting -> Need Production type of data
* Create Mock or Sample Production like Data for validation
* LakeFS allows to **create Test Branch** (having Production like data) and its a meta data only operation
* LakeFS uses ZERO COPY Cloning (Pointer Reference  to the Production data) and get access to all of the data without duplicating it
* Reference: https://www.youtube.com/watch?v=hpgrJHLqQck&t=1s



## Data Exploration and Cleaning in Staging Area (Branch)
## Get Row Count and Schema outlook
df.count()
df.printSchema()

## Checking for Null or nan
df.select([count(when(isnan(c) |col(c).isnull(),c)).alias(c) for c in df_columns] ).show()

Data Cleaning is done in the Staging branch and once the data is clean we push the data to Production branch

## Writing the Transformed Parquet files to the Staging Area
df.write.option("Header",True)\
        .partitionBy("country")\
        .mode("append")\
        .parquet(f"{staging_long_path}/analytics/movies-by-country-Parquet)

## Push the cleaned data from Staging into Production 


**How LakeFS provides development environment **
![image](https://github.com/sandeeprao003/Data-Engineering-in-Practice/assets/7313410/1c3068f8-c371-4f31-a6a2-fe59578280c3)

**Creating Test Branch from S3:**
![image](https://github.com/sandeeprao003/Data-Engineering-in-Practice/assets/7313410/87a3091b-f343-4f95-a8c1-24b8a072ebf5)


## Data Quality Attributes: 

![image](https://github.com/sandeeprao003/Data-Engineering-in-Practice/assets/7313410/6b51f570-38df-40cf-a59b-910760ed2d51)

