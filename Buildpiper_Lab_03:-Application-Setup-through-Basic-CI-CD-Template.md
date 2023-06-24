# Application Setup

As we have already set up the Database. 

### Let's Begin

In this section of the lab, we'll onboard the teamname-microservice Service under your team-application.

Prerequisites

- Team-Application

- Setup Repo Integration

- Setup Environments

- Setup Database

Follow the steps below for onboarding the application.

Step 1: Click on Service Overview in your `<teamname>-application` and Click on Add Service.

![Screenshot 2023-06-23 014714](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/d23be7f9-a85b-48dc-aec5-af4f9d99a3fc)&nbsp;

Step 2: Enter your service name and then click on `Save & Continue`.

- Follow this naming convention `<yourteamname-microservicename>`

![Screenshot 2023-06-23 001348](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/3d47e234-c418-4255-937b-d55473d57945)&nbsp;

Step 3: Select the following details below. 

- Environment: dev

- User Access Role Groups: `DEV` and `DEVOPS`

- Select Job Template Version 2: Basic-CI

![Screenshot 2023-06-23 001705](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/cf532688-5739-4a00-b1fe-ba9d686d2832)&nbsp;

Step 4: Click on `Save and Continue`.

## **Build**

- Now, click on Configure Build.

![Screenshot 2023-06-23 001821](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/b508aed8-5ca5-4401-b7a9-7331777c39d2)&nbsp;

- Select the OT-Microservice : https://github.com/opstree/OT-Microservices and click on Load Branches.

- Select the following details below:

  - Select Branch: Master

  - Build Context: type `employee/`

  - Enter Docker File Path: `Dockerfile` and then click on Continue.

![Screenshot 2023-06-23 054343](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/2e49afb0-fc4e-4e93-bad5-94f209c92c5d)&nbsp;

  - Select the Language: Golang and then click on Continue.

![Screenshot 2023-06-23 054523](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/fd1770a3-2525-4356-833f-4d1448a62b93)&nbsp;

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

## **Deployment**
 
---
### **Note** 

Before proceeding ahead with the deployment. We need to need to update a config.yaml

- Let's say first we are creating it for dev environment. We need to click on your teamname-application and then Environment Overview.

![Screenshot 2023-06-23 180107](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/942cb86c-b1ab-4115-989c-0917ccdf4acd)&nbsp;

- Click on `CONFIG MAPS` and and then `Add ConfigMap`

![Screenshot 2023-06-23 181026](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/d1716adc-4a99-4f4a-ae04-4731f32a407a)&nbsp;

- Select the Upload a file against a Key. Enter the Key name e.g.:employee.cfg and upload a file with the below context e.g.:config.yaml.

```
---
elasticsearch:
  enabled: true
  host: http://<Update your service name of your db>:9200
  username: elastic
  password: elastic

employee:
  api_port: "8083"

```

![Screenshot 2023-06-23 183833](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/8b80f7f2-a752-4966-8097-d4e880ac336a)&nbsp;

- Click on Save.
---

- To Deploy the Image first we need to configure DEPLOY DETAILS. And We can perform this task using BuildPiper-UI. So return to your previous tab for BuildPiper-UI section.

![Screenshot 2023-06-23 004933](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/ad6e6ae4-febd-457e-bc47-60b8bc07528c)&nbsp;

- Fill in the Required Details for Deployment section and Access Level and click on Continue.

  - Service Name: your-teamname-application-dev-dev # This name will come automatically

  - Image Name: your-teamname-application/dev/dev # This name will come automatically

  - Deployment Name: your-teamname-application-dev-dev # This name will come automatically

  - Desired Replica Count: 1 # This name will come automatically

![Screenshot 2023-06-23 005234](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/0d554ac3-6c95-4a25-88a0-8c2200937896)&nbsp;

  - Click on Access Level and select Ingress Type: Choosing it as Private as it is a Database
  
  - Name: ot-employee
  
  - Port: 8083
  
  - Target Port: 8083
  
  - Click on Update and then Continue.

![Screenshot 2023-06-23 055254](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/010660a7-af11-485f-a680-7ce12e68cd82)&nbsp;

- Fill in the Required Details for Request Quota and click on Continue.

  - Request Memory Quota: 300

  - Request CPU Quota: 300

  - Limit Memory Quota: 1500

  - Limit CPU Quota: 1500

![Screenshot 2023-06-23 005428](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/e8c35d6a-1d71-439c-9d41-b71ebf977218)&nbsp;

- Enter the provided ConfigMap details and then click on Continue.

  - ConfigMap Name: employee-cfg

  - Volume Mount Path: /root/config

![Screenshot 2023-06-23 130021](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/0a5a3b22-616c-4906-9fd4-0530b2948fda)&nbsp;

- Enter the provided Raw Key Value Pair in Env Variables and then click on Continue.

  - Key: CONFIG_FILE

  - Value: /root/config/config.yaml

![Screenshot 2023-06-23 131001](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/14c2bad9-98f8-46cb-aae6-bd61de934dd1)&nbsp;

- Enter the readiness health check provided details below and then click on Continue.

  - Execution Type: URL or Path

  - URL or Path: /employee/healthz

  - Port: 8083

  - Delay: 20

  - Period: 5

  - Timeouts: 10

  - Failure: 3

![Screenshot 2023-06-23 132341](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/80e5f1df-db0a-494a-9d0a-49dd8b89b77a)&nbsp;

- Leave rest of the values as default and then click on Submit.

![Screenshot 2023-06-23 132826](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/af2c8e59-37fa-44b2-8456-b3ac8dc0b1e0)&nbsp;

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

![Screenshot 2023-06-23 055523](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/081a7e95-b39b-4a65-b69b-4a6861410150)&nbsp;

## Hurrayy!!! Microservice Build and Deployment has been done with the Basic CI/CD.. 