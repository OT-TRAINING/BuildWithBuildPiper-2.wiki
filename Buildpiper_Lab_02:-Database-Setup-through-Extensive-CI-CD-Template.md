# Database Setup

As we are already done with the Basic CI/CD. Let's move ahead with the Extensive CI/CD. We will use the [Repo Link](https://github.com/opstree/OT-Microservices).

### Let's Begin

In this section of the lab, we'll onboard the teamname-database service under your team-application.

Prerequisites

- Team-Application

- Setup Repo Integration

- Setup Environments

- Setup Service

Follow the steps below for onboarding the application.

## **Build**

- Go to your team-application and click on Edit.

![Screenshot 2023-06-23 050355](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/4e202712-ac01-4f61-a3d0-d51600046794)&nbsp;

- Select `Extensive-CI` template from the dropdown and Click on `Save & Continue`.

![Screenshot 2023-06-23 023532](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/bb992a4d-f850-44bc-b56c-9d5e0f444b12)&nbsp;

- You can validate your updated job template once it is updated. You can click on `Build` and then `Trigger Build`.

![Screenshot 2023-06-23 050931](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/20206bc2-239e-428f-89d7-464834f6e04e)&nbsp;

- Scroll down and click on Build#{BuildNumber} to check the status and logs of the Build Image.

![Screenshot 2023-06-23 051132](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/de837700-80ca-416d-8128-58ccb1ffbbc4)&nbsp;

- As we can see that our Build Job completed successfully. 

![Screenshot 2023-06-23 051521](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/dbf1a71c-2d4f-4c44-82d0-a2d18ecdcfcd)&nbsp;


## **Deployment**

- Click on Deploy icon, select tag and Click on Trigger Deploy button.

  - tag: latest

![Screenshot 2023-06-23 052041](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/56eb52de-50af-44bf-b708-90e2247a98f8)&nbsp;

- For checking the running status of your deploy details. Click on Deploy${BuildNumber}.

![Screenshot 2023-06-23 052357](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/d89876d5-d6ad-4cd0-a93d-e275d73cfa81)&nbsp;

- You can see the logs.

![Screenshot 2023-06-23 052632](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/c32442e7-06a4-422e-86d7-ec9faa11035a)&nbsp;

- You can also visualize your pod deployment by clicking on the Monitoring icon.

![Screenshot 2023-06-23 052939](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/adb9ce65-cfec-49c3-8d51-f1d7c79a2dad)&nbsp;

![Screenshot 2023-06-23 052731](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/80e6d5ae-e567-4749-9229-37c86436d24c)&nbsp;

## Hurrayy!!! Microservice Build and Deployment has been done with the Extensive CI/CD. 