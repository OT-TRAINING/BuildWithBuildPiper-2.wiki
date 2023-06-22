# Database Setup

Before proceeding with the Microservice deployment it is a must to have the Database setup done. We have attached [Repo Link](https://github.com/opstree/OT-Microservices) for your reference.

### Let's Begin

In this section of the lab, we'll onboard the Backend-DB Service.

Onboard the Backend-DB service under your team-application

Prerequisites

- Your-Team-Application

- Setup Environments

Follow the steps below for onboarding the database.

Step 1: Create your environment by clicking on your application name and select the Environment Overview.

<image>

Step 2: 

<image>

Step 3: Click on Service Overview in your teamname-application and Create a Service.

<image>

Step 4: Enter your service name and then click on `Save & Continue`.

- Follow this naming convention `<yourteamname>-db`

<image>

Step 5: Select the following details below. 

- Environment: dev

- User Access Role Groups: `DEV` and `DEVOPS`

- Select Job Template Version 2: Basic-CI

<image>

Step 6: Click on `Save and Continue`.

Step 7: Now, click on Configure Build.

<image>

Step 8: Select the OT-Microservice : https://github.com/opstree/OT-Microservices and click on Load Branches.

Step 9: Select the following details below:

- Select Branch: Master

- Build Context: type `elasticsearch`

- Enter Docker File Path: `Dockerfile` and then click on Continue.

- Select the Language: Other and then click on Continue.

- Skip and click on Continue.

- Click on Submit.





