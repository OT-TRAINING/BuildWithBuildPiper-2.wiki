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

![Screenshot 2023-06-23 023532](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/bb992a4d-f850-44bc-b56c-9d5e0f444b12)&nbsp;

- You can validate your updated job template once it is updated. You can click on `Build` and then `Trigger Build`.

![Screenshot 2023-06-23 024628](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/f421ab1c-f229-4530-a001-e5c701716a5a)&nbsp;

- Scroll down and click on Build#{BuildNumber} to check the status and logs of the Build Image.

![Screenshot 2023-06-23 031321](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/59c2ab43-7256-4d35-9448-c5f64ad35a83)&nbsp;

- As we can see that our Build Job completed successfully. 

![Screenshot 2023-06-23 031623](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/503f789d-c931-40d2-9a75-313e4b03f8fb)&nbsp;


## **Deployment**

- Click on Deploy icon, select tag and Click on Trigger Deploy button.

  - tag: latest

![Screenshot 2023-06-23 033049](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/37df1e34-ea96-4991-b722-97bec10506de)&nbsp;

- For checking the running status of your deploy details. Click on History.

![Screenshot 2023-06-23 033301](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/672d47f2-6d1e-495b-8a98-77db7c4729fa)&nbsp;

- After clicking on deploy and then on the latest build. You can see the logs.

![Screenshot 2023-06-23 033425](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/9798b06e-981e-4d3d-890f-18a0735f86d7)&nbsp;

- You can also visualize your pod deployment by clicking on the Monitoring icon.

![Screenshot 2023-06-23 033900](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/47cb0e2d-a0ec-42ea-9f99-1c0508be66e3)
&nbsp;

![Screenshot 2023-06-23 033709](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/0ffc2f0b-7483-4218-bb16-81f8938e9d0a)&nbsp;

## Hurrayy!!! Microservice Build and Deployment has been done with the Go-Extensive CI/CD. 