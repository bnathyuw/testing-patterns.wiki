# What is it?

Deploying the system to production before testing it.

Actual implementations vary widely:

* The only shared environment is Production. 
* Unit tests are run before deployment, but deployed tests wait till after deployment to Production.
* No automated tests are run, but live traffic is closely monitored.
* Production releases can be rolled back at the first sign of regressions.