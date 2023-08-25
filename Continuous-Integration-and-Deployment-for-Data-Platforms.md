# CI/CD for data engineers and ML Ops
* Data Environment -> Split into 1)Live and 2)Staging
* This is to test ETL services and pipelines before pushing it to production
* Data Environment -> Set of application + Physical infra enables data storage + Transfer and processes Data

# ETL Services built in Python + Deployed with IAC using Github Actions
* Using CI/CD tools such as GoCD, Code Pipeline, Docker, Kubernetes, Circle CI, Travis CI, etc. dev teams now can build, test, and deploy things independently and automatically.
## When do we use CI/CD for data platforms?
* With CI/CD tools - provision, deploy and manage resource needed for data pipelines (S3, Serverless Microservices for ETL taskS)
* With AWS Cloudformation or Terraform can manage infrastructure with ease to provision resources for testing, staging and live environment
* SQL Unit tests can be automated to test the ETL logic behind the data Transformation
* GIT Hub Actions workflow can complies out SQL scripts and run unit tests
   







