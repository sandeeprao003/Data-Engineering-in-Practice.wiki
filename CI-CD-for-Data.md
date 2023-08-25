# Why CI/CD for Data? 

* Data Pipelines feed data from Data lake -> Business Users
* Production data must be checked for Data Governance policies which includes File Format Validation, Schema Check, or an exhaustive PII( Personal Identifiable Information) Data removable from organization's data.
* Implement Quality gates to ensure the data quality, which means run continuous integrtaion (CI) test on the data, and only of Data Governance are met can the data can be promoted to production for business use. 
* Every update to the Production Data, run CI Test and only then promote the data to production.

# How to Implement CI/CD for the Data with LakeFS ( similar like GIT)



