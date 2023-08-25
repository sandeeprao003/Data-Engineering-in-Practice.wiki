# 1: ETL Testing with Isolated Dev/Test Environments using LakeFS

## Create Dev/Test Data Environments with lakeFS
* Need to test Data Pipeline in Production kind of setting -> Need Production type of data
* Create Mock or Sample Production like Data for validation
* LakeFS allows to **create Test Branch** (having Production like data) and its a meta data only operation
* LakeFS uses ZERO COPY Cloning (Pointer Reference  to the Production data) and get access to all of the data without duplicating it
* Reference: https://www.youtube.com/watch?v=hpgrJHLqQck&t=1s



## Data Exploration and Cleaning in Staging Area (Branch)
* Get Row Count and Schema outlook
* Checking for Null or nan

Data Cleaning is done in the Staging branch and once the data is clean we push the data to Production branch


**How LakeFS provides development environment **
![image](https://github.com/sandeeprao003/Data-Engineering-in-Practice/assets/7313410/1c3068f8-c371-4f31-a6a2-fe59578280c3)

**Creating Test Branch from S3:**
![image](https://github.com/sandeeprao003/Data-Engineering-in-Practice/assets/7313410/87a3091b-f343-4f95-a8c1-24b8a072ebf5)


# 2: Property Test using QuickCheck


