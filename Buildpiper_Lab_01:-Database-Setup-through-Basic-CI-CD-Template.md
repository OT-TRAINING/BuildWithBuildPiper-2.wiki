# Database Setup

Before proceeding with the Microservice deployment it is a must to have the Database setup done. We have attached [Repo Link](https://github.com/opstree/OT-Microservices) for your reference.

### Let's Begin

In this section of the lab, we'll onboard the teamname-database Service under your team-application.

Prerequisites

- Your-Team-Application

- Setup Environments

Follow the steps below for onboarding the database.

Step 1: Fork the [Repository](https://github.com/opstree/OT-Microservices) in your github account.

![Screenshot 2023-06-23 03558](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/826b768d-a57e-4bbd-b41d-2f883c2fe4ad)&nbsp;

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

- Follow this naming convention `<yourteamname-database>`

![Screenshot 2023-06-23 035731](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/06ab0407-d2de-4ef1-a900-41ae7b151c04)&nbsp;

Step 7: Select the following details below. 

- Environment: dev

- User Access Role Groups: `DEV` and `DEVOPS`

- Select Job Template Version 2: Basic-CI

![Screenshot 2023-06-23 001705](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/cf532688-5739-4a00-b1fe-ba9d686d2832)&nbsp;

Step 8: Click on `Save and Continue`.

## **Build**

- Now, click on Configure Build.

![Screenshot 2023-06-23 035911](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/bb2116e9-d335-44e2-a83c-92be591c2c38)&nbsp;

- Select the OT-Microservice : https://github.com/opstree/OT-Microservices and click on Load Branches.

- Select the following details below:

  - Select Branch: Master

  - Build Context: type `elasticsearch`

  - Enter Docker File Path: `Dockerfile` and then click on Continue.

![Screenshot 2023-06-23 040021](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/6daf99cf-2107-4766-95f3-8169e5462dd2)&nbsp;

  - Select the Language: Other and then click on Continue.

![Screenshot 2023-06-23 040050](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/0d08c426-35fc-4f0b-9007-db7766f94795)&nbsp;

- Skip and click on Continue.

![Screenshot 2023-06-23 040106](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/361713d2-5c85-4167-acee-9c992b6ad63a)&nbsp;

- Click on Submit.

![Screenshot 2023-06-23 040119](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/ae22519e-4af6-420c-bd09-f9ebb85067e1)&nbsp;

- Click on Build Button and then Trigger Build.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/f86fb02a-7d67-4eb9-9cbb-750451138cb4)&nbsp;

- Scroll down and click on `Build#{BuildNumber}`, if you want to see the status and logs of the Build Image. 

![Screenshot 2023-06-23 040640](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/a2d39346-a755-4e15-8d7e-7207cad91d6c)&nbsp;

- As we can see that our Build Job completed successfully. 

![Screenshot 2023-06-23 040708](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/6379c0dc-eca8-408c-af8a-d4a99aed950d)&nbsp;

## **Deployment**
 
- To Deploy the Image first we need to configure DEPLOY DETAILS. And We can perform this task using BuildPiper-UI. So return to your previous tab for BuildPiper-UI section.

![Screenshot 2023-06-23 041015](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/290192f3-23c5-459a-bda2-b3e49513e64d)&nbsp;

- Fill in the Required Details for Deployment section and Access Level and click on Continue.

  - Service Name: your-teamname-application-dev-dev # This name will come automatically

  - Image Name: your-teamname-application/dev/dev # This name will come automatically

  - Deployment Name: your-teamname-application-dev-dev # This name will come automatically

  - Desired Replica Count: 1 # This name will come automatically

![Screenshot 2023-06-23 041057](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/4beef716-71b8-42b3-b155-6f19d6a991b6)&nbsp;

  - Click on Access Level and select Ingress Type: Choosing it as Private as it is a Database
  
  - Name: es-port
  
  - Port: 9200
  
  - Target Port: 9200
  
  - Click on Update and then Continue.

![Screenshot 2023-06-23 041223](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/0fe55881-167e-44fc-b1ae-9cbb2cd01a78)&nbsp;

- Fill in the Required Details for Request Quota and click on Continue.

  - Request Memory Quota: 300

  - Request CPU Quota: 300

  - Limit Memory Quota: 1500

  - Limit CPU Quota: 1500

![Screenshot 2023-06-23 041305](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/1c692dd8-5448-4641-b832-9894183f03bf)&nbsp;

- Leave all the values as default and then click on Submit.

![Screenshot 2023-06-23 041339](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/263f635d-aef4-4e82-918b-114a200ecc2e)&nbsp;

- Let's deploy the image

- Click on Deploy icon, select tag and Click on Trigger Deploy button.
  - tag: latest

![Screenshot 2023-06-23 044926](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/737a8d1a-9a3d-4e59-8ec5-791f774c6aa4)&nbsp;

- For checking the running status of your deploy details. Scroll down and click on Deploy#{Build Number}.

![Screenshot 2023-06-23 045142](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/7c33ee70-74c3-40bc-ad64-4d5a7301fa0f)&nbsp;

- You can see the logs.

![Screenshot 2023-06-23 041558](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/2cfec484-eaac-4726-b9f0-cb25acc1b6fb)&nbsp;

- You can also visualize your pod deployment by clicking on Monitoring icon.

![Screenshot 2023-06-23 045718](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/0e9f7c55-f7e0-43e1-a1f6-c33a9a041481)&nbsp;

![Screenshot 2023-06-23 041747](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/d51f3f80-0b8d-4bb0-9e93-60e4b711df07)&nbsp;

## Hurrayy!!! Microservice Build and Deployment has been done with the Basic CI/CD.....