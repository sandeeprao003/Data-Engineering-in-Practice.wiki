# Why CI/CD for Data? 

* Data Pipelines feed data from Data lake -> Business Users
* Production data must be checked for Data Governance policies which includes File Format Validation, Schema Check, or an exhaustive PII( Personal Identifiable Information) Data removable from organization's data.
* Implement Quality gates to ensure the data quality, which means run continuous integrtaion (CI) test on the data, and only of Data Governance are met can the data can be promoted to production for business use. 
* Every update to the Production Data, run CI Test and only then promote the data to production.

# How to Implement CI/CD for the Data with LakeFS ( similar like GIT)
*  Like GIT, lakeFS provides hooks that allow automation of checks and validations of data on the LakeFS Branches
*  The Checks can be triggered by data operations like committing, merging etc
*  hooks are run remotely on a server, and they are guaranteed to run when the appropriate events is triggered

## Below hooks are supported by LakeFS, you can implement CI/CD pipelines on your data lakes
* pre-merge
* pre-commit



References:
https://github.com/treeverse/lakeFS-hooks#included-webhooks














