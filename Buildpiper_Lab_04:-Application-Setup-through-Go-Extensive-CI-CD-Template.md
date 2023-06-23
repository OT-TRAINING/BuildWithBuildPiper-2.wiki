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

![image (2)](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/135954860/320567a0-8fdb-4571-bbb0-90971773d5ed)


- You can validate your updated job template once it is updated. You can click on `Build` and then `Trigger Build`.

![image (3)](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/135954860/c136978a-baed-4194-ad48-fb687cbf61b0)


- Scroll down and click on Build#{BuildNumber} to check the status and logs of the Build Image.

![image (4)](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/135954860/26cbabad-ddf5-4629-87fd-19077d946820)

- As we can see that our Build Job completed successfully. 
![image (5)](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/135954860/2af5fdae-4112-4486-a14b-8442d32e7d3c)



## **Deployment**

- Click on Deploy icon, select tag and Click on Trigger Deploy button.

  - tag: latest

![image (7)](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/135954860/3a2a4d60-fdd8-4c49-b688-99ea45cfcfa0)

- For checking the running status of your deploy details. Click on History.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/135954860/39f7f5a3-5907-4928-bf97-4b7bce84cba9)

- After clicking on deploy and then on the latest build. You can see the logs.

![Screenshot 2023-06-23 033425](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/9798b06e-981e-4d3d-890f-18a0735f86d7)&nbsp;

- You can also visualize your pod deployment by clicking on the Monitoring icon.

![Screenshot 2023-06-23 033900](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/47cb0e2d-a0ec-42ea-9f99-1c0508be66e3)
&nbsp;

![Screenshot 2023-06-23 033709](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/0ffc2f0b-7483-4218-bb16-81f8938e9d0a)&nbsp;

## Hurrayy!!! Microservice Build and Deployment has been done with the Go-Extensive CI/CD. 