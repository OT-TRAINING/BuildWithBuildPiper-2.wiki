# Database Setup

Before proceeding with the Microservice deployment it is a must to have the Database setup done. We have attached [Repo Link](https://github.com/opstree/OT-Microservices) for your reference.

### Let's Begin

In this section of the lab, we'll onboard the Backend-DB Service.

Onboard the Backend-DB service under your team-application

Prerequisites

- Your-Team-Application

- Setup Environments

Follow the steps below for onboarding the database.

Step 1: Fork the [Repository](https://github.com/opstree/OT-Microservices) in your github account.

![Screenshot 2023-06-23 013558](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/826b768d-a57e-4bbd-b41d-2f883c2fe4ad)&nbsp;

Step 2: Now integrate [Repository](https://github.com/opstree/OT-Microservices) with the buildpiper and click on Add Repo.

![Screenshot 2023-06-23 013819](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/e408c88a-4117-4ff9-a649-0907e70a33d0)&nbsp;

Step 3: Select the `Github`.

![Screenshot 2023-06-23 014234](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/02d94dd5-bc65-499e-9dba-242eaf039db1)&nbsp;

Step 4: Enter the following details and you can keep the blank `Secrets` as it is a public repo.

- Follow this naming convention `<yourteamname-microservicename>`

![Screenshot 2023-06-23 000726](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/52c75e9f-d8e0-484c-995d-5b9024b88d44)&nbsp;

Step 5: Click on Service Overview in your `<teamname>-application` and Click on Add Service.

![Screenshot 2023-06-23 014714](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/d23be7f9-a85b-48dc-aec5-af4f9d99a3fc)&nbsp;

Step 6: Enter your service name and then click on `Save & Continue`.

- Follow this naming convention `<yourteamname-microservicename>`

![Screenshot 2023-06-23 001348](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/3d47e234-c418-4255-937b-d55473d57945)&nbsp;

Step 7: Select the following details below. 

- Environment: dev

- User Access Role Groups: `DEV` and `DEVOPS`

- Select Job Template Version 2: Basic-CI

![Screenshot 2023-06-23 001705](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/cf532688-5739-4a00-b1fe-ba9d686d2832)&nbsp;

Step 8: Click on `Save and Continue`.

Step 9: Build 

- Now, click on Configure Build.

![Screenshot 2023-06-23 001821](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/b508aed8-5ca5-4401-b7a9-7331777c39d2)&nbsp;

- Select the OT-Microservice : https://github.com/opstree/OT-Microservices and click on Load Branches.

- Select the following details below:

  - Select Branch: Master

  - Build Context: type `elasticsearch`

  - Enter Docker File Path: `Dockerfile` and then click on Continue.

![Screenshot 2023-06-23 002315](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/8ee988d8-461f-4468-9a51-6a1ae82aea6c)&nbsp;

  - Select the Language: Other and then click on Continue.

![Screenshot 2023-06-23 002657](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/b67c4600-96d6-4792-82ac-3e2a4cfb654d)&nbsp;

- Skip and click on Continue.

![Screenshot 2023-06-23 003224](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/2adf4e53-8bba-437a-bc25-6be478b75a29)&nbsp;

- Click on Submit.

![Screenshot 2023-06-23 003256](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/62a47fbb-e8cd-4d6e-9b7b-0da61e3256a5)&nbsp;

- Click on Build Button and then Trigger Build.

![Screenshot 2023-06-23 003631](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/12c2f2b3-302f-47b8-911b-d27bc23be407)&nbsp;

- Scroll down and click on `Build#{BuildNumber}`, if you want to see the status and logs of the Build Image. 

![Screenshot 2023-06-23 004059](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/68c89466-e03b-478c-99b7-171624024296)&nbsp;

- As we can see that our Build Job completed successfully. 

![Screenshot 2023-06-23 004244](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/4c55d110-4f12-40ef-b1f7-6581e79ecf53)&nbsp;

## **Step 10: Now, we will proceed with the deployment.**
 
- To Deploy the Image first we need to configure DEPLOY DETAILS. And We can perform this task using BuildPiper-UI. So return to your previous tab for BuildPiper-UI section.

![Screenshot 2023-06-23 004933](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/ad6e6ae4-febd-457e-bc47-60b8bc07528c)&nbsp;

- Fill in the Required Details for Deployment section and Access Level and click on Continue.

  - Service Name: your-teamname-application-dev-dev # This name will come automatically

  - Image Name: your-teamname-application/dev/dev # This name will come automatically

  - Deployment Name: your-teamname-application-dev-dev # This name will come automatically

  - Desired Replica Count: 1 # This name will come automatically

![Screenshot 2023-06-23 005234](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/0d554ac3-6c95-4a25-88a0-8c2200937896)&nbsp;

  - Click on Access Level and select Ingress Type: Choosing it as Private as it is a Database
  
  - Name: es-port
  
  - Port: 9200
  
  - Target Port: 9200
  
  - Click on Update and then Continue.

![Screenshot 2023-06-23 005331](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/0eaf10dc-cf01-4f97-b365-1e09637dace3)&nbsp;

- Fill in the Required Details for Request Quota and click on Continue.

  - Request Memory Quota: 300

  - Request CPU Quota: 300

  - Limit Memory Quota: 1500

  - Limit CPU Quota: 1500

![Screenshot 2023-06-23 005428](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/e8c35d6a-1d71-439c-9d41-b71ebf977218)&nbsp;

- Leave all the values as default and then click on Submit.

![Screenshot 2023-06-23 005556](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/96c19219-dbe2-4891-9d2c-694f0cf522c5)&nbsp;

- Let's deploy the image

- Click on Deploy icon, select tag and Click on Trigger Deploy button.
  - tag: latest

![Screenshot 2023-06-23 010153](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/c68a4130-cc1f-42f7-be61-4ea14e0d6dfa)&nbsp;

- For checking the running status of your deploy details. Click on History.

![Screenshot 2023-06-23 015312](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/843b9dc9-b5e4-4838-a5c4-1c8fe3af0b05)&nbsp;

- After clicking on deploy and then on the latest build. You can see the logs.

![Screenshot 2023-06-23 012220](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/f82183ac-4f0d-4fc9-a8d9-e935d6f2236f)&nbsp;

- You can also visualize your pod deployment by clicking on Monitoring icon.

![Screenshot 2023-06-23 011131](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/3e57f047-c445-49b4-87d6-789ec20c6c3a)&nbsp;

## Hurrayy!!! Microservice Build and Deployment has been done with the Basic CI/CD. 