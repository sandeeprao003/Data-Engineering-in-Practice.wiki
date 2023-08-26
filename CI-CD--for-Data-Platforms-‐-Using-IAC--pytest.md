# CI/CD for data engineers and ML Ops
* Data Environment -> Split into 1)Live and 2)Staging
* This is to test ETL services and pipelines before pushing it to production
* Data Environment -> Set of application + Physical infra enables data storage + Transfer and processes Data

# ETL Services built in Python + Deployed with IAC using Github Actions
* Using CI/CD tools such as GoCD, Code Pipeline, Docker, Kubernetes, Circle CI, Travis CI, etc. dev teams now can build, test, and deploy things independently and automatically.
## When do we use CI/CD for data platforms?
* With CI/CD tools - provision, deploy and manage resource needed for data pipelines (S3, Serverless Microservices for ETL taskS)
* With AWS Cloudformation or Terraform can manage infrastructure with ease to provision resources for testing, staging and live environment
* **SQL Unit tests**:  can be automated to test the ETL logic behind the data Transformation
* **UNIT Test**: GIT Hub Actions workflow can complies SQL scripts and run unit tests
* **Integration Test** : ETL Process Validation can be done by automated integration Testing. 
* **Monitoring Data Pipeline**: Using CI/CD IAC to provision Notification Topics and Alarms for ETL resources, ie lambda. 
* Receive Notification - via selected channel if something is wrong with ETL Channels ( Ex: Number of Error reaches Threshold)
Cloud formation Example is below:

# Setting up CI/CD pipleline for a data platform
1. Create Repository : store the ETL Scripts
1. Build Setup : to collect all required code package to compile the service. For AWS Lambda services to load S3 -> Lambda, we need to build the package

![image](https://github.com/sandeeprao003/Data-Engineering-in-Practice/assets/7313410/96c5728a-ed17-4b3c-a141-22ed26344e0c)
![image](https://github.com/sandeeprao003/Data-Engineering-in-Practice/assets/7313410/c3c55c5e-917e-4168-8782-c6abfeda50e8)

1. Testing : Both Unit and Integration Test written using pytest Framework and configure Gitflow Actions to run "**pytest test.py**" or **npm run test** for our **AWS lambda** everytime we merge into master branch.  
1. Deploy Staging : After successful build + Test - > Deploy in Staging Environment -> Configure CI/CD pipeline to access setting relevant to particular **environment using IAC  ** and finally deploy.
![image](https://github.com/sandeeprao003/Data-Engineering-in-Practice/assets/7313410/f04ecacd-a712-419e-a688-f12d676f5280)


# References: 
https://towardsdatascience.com/continuous-integration-and-deployment-for-data-platforms-817bf1b6bed1


![image](https://github.com/sandeeprao003/Data-Engineering-in-Practice/assets/7313410/1fa3acf1-ace2-4345-a9b5-7ffddeddd028)





