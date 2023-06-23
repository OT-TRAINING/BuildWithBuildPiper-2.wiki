# Application Setup

As we are already done with the Basic CI/CD. Let's move ahead with the Go-Extensive CI/CD. We will use the [Repo Link](https://github.com/opstree/OT-Microservices).

### Let's Begin

In this section of the lab, we'll onboard the teamname-microservice service under your team-application.

Prerequisites

- Team-Application

- Setup Repo Integration

- Setup Environments

- Setup Service

Follow the steps below for onboarding the application.

## **Build**

- Go to your team-application and click on Edit.

![Screenshot 2023-06-23 023055](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/8807e7ef-7c8b-4977-ae86-81d8c3518989)&nbsp;

- Select `Go-Extensive-CI` template from the dropdown and Click on `Save & Continue`.

![Screenshot 2023-06-23 113435](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/f91158a7-0175-417d-8e56-9db02bec40d0)&nbsp;

- You can validate your updated job template. You can click on `Build` and then `Trigger Build`.

![Screenshot 2023-06-23 113925](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/8647639d-4e31-4bf4-9db6-cc84326ee3e1)&nbsp;

- Scroll down and click on Build#{BuildNumber} to check the status and logs of the Build Image.

![Screenshot 2023-06-23 115320](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/cc332759-3833-467b-9f16-a3addb19952e)&nbsp;

- As we can see that our Build Job completed successfully. 

![Screenshot 2023-06-23 114825](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/de648bf2-8be5-40d6-af30-3dd20f3ef3a8)&nbsp;

## **Deployment**

- Click on Deploy icon, select tag and Click on Trigger Deploy button.

  - tag: latest

![Screenshot 2023-06-23 115741](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/3f616903-f603-4790-a0b0-70141cb4583f)&nbsp;

- For checking the running status of your deploy details. Click on History.

![Screenshot 2023-06-23 120139](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/94194943-43a9-4686-a669-02fa242ddec1)&nbsp;

- After clicking on deploy and then on the latest build. You can see the logs.

![Screenshot 2023-06-23 033425](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/9798b06e-981e-4d3d-890f-18a0735f86d7)&nbsp;

- You can also visualize your pod deployment by clicking on the Monitoring icon.

![Screenshot 2023-06-23 033900](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/47cb0e2d-a0ec-42ea-9f99-1c0508be66e3)&nbsp;

![Screenshot 2023-06-23 033709](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/0ffc2f0b-7483-4218-bb16-81f8938e9d0a)&nbsp;

## Hurrayy!!! Microservice Build and Deployment has been done with the Go-Extensive CI/CD. 