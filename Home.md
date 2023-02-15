# Recreating Remote Science
## Overview
Here is a step by step guide to recreate a Remote Science project.\
Before following this guide, please read about the required [system architecture](https://github.com/adifalach/RemoteScience#system-architechture). When you create a new project for a different experiment your architecture should not change, except you will need to make a few adjustments to fit the new experiment - since the physical system and the parameters for the experiment would be different. This mainly means to update the code for the arduino (that runs the experiment), and change the parameters through the flow of the data. You will also need to change certificates and keys in our code to the credentials you will create throughout this guide. Along the guide, we mark with ✍🏻 steps where you need to make such changes in our code.
### Requirements in order to complete this guide:
1. An experiment system for the experiment you want to conduct, with the relevant code to start and end an experiment.\
For example, see our arduino files [here](https://github.com/adifalach/RemoteScience/tree/main/remote-science-arduino).\
This is the connection diagram for the Arduino in our experiment - a pendulum:\
![System Connection Diagram](https://github.com/adifalach/RemoteScience/blob/main/assets/remoteScienceConnectionDiagram.jpeg)
2. A Raspberry Pi 4 with curl and libssl installed on it.
3. An aws accounnt
## Step 1: Connect the Arduino to Raspberry Pi
The arduino controller should be able to control the motors and sensors in your experiment, and support start and end functions for an experiment.\
✍🏻 Now, we would like it to receive the commands from the Raspberry Pi - to do this, copy the code from [our relevant arduino code](https://github.com/adifalach/RemoteScience/blob/main/remote-science-arduino/CNC_Shield_Demo.ino), and adjust it to parse your parameters and call your functions for your experiment.
## Step 2: Configure the Raspberry Pi
1. First, in order to enable communication between the Raspberry Pi to our amazon services, you need to register the Raspberry Pi as a "thing" in aws IoT Core. Go to your aws account, open IoT Core and follow [this guide](https://docs.aws.amazon.com/iot/latest/developerguide/create-iot-resources.html). Keep the certificate files from this step.
2. Next, copy the code from [our raspberry pi code](https://github.com/adifalach/RemoteScience/blob/main/remote-science-pi/raspberry_main.py) to your Raspberry Pi.\
This code does a few things:
* ✍🏻 Manage the communication with aws services - receiving commands from the user (start experiment) and updating when an experiment is completed. In order for this to work, you will need to change the certificates in the code to those you downloaded in the previous step, and update the parameters (every command that uses them) to match the parameters in your experiment.
* ✍🏻 Pass commands to the arduino, receive data and parse it - here you will need to update the parameters as well.
* Upload the results file to S3 - leave it for now, we will come back to fix this later (see step 4).
* Livestream the experiment to youtube live - leave it for now, we will come back to fix this later (see step 5).\
NOTE: you should make sure that the config.json file and the relevant keys and certificates are placed respectively to your code.
## Step 3: Create Lambda Functions and Gateway API
As explained in the [system architecture](https://github.com/adifalach/RemoteScience#system-architechture) section, this step allows us to create an API for updating the shadow (sending commands to the Raspberry Pi and receiving data from it in return).
### lambda functions:
Go to your aws account -> Lambda Console -> Create Function, name the function, choose Python 3.8 Runtime and Create.\
✍🏻 Replace the code with the relevant python code (Shadow_Status_Check and Shadow_Update, for reference - here are [our Shadow_Update](https://github.com/adifalach/RemoteScience/blob/main/remote-science-lambdas/Shadow_Update_Experiment.py) and [our Shadow_Status_Check](https://github.com/adifalach/RemoteScience/blob/main/remote-science-lambdas/Shadow_Get_Results.py)), and Deploy.\
Our lambda functions need permissions to access the Raspberry Pi, here is how to configure it:\
Go to your aws account -> IAM -> Role -> Create Role. For AWS service choose Lambda, In permissions policies add "AWSIoTDataAccess", fill the name and create. Next, Go to each Lambda function -> Configuration -> Permissions, and attach the role you just created.
### shadows:
Create shadows for your experiment. We used 2 different shadows - a classic shadow for passing the experiment requests and a named shadow for returning the results - both have the same configurations. Learn about shadows and how to do work with them [here](https://docs.aws.amazon.com/iot/latest/developerguide/iot-device-shadows.html). 

### Gateway API:
Go to your aws account -> Amazon API Gateway -> Create API -> REST API. Choose Build, name the API, keep the defaults and Create.\
After creating the API, create a child resource 'shadow-state' (make sure CORS is enabled! sometimes it is not enabled automatically and you need to add the relevant headers manually), create GET and POST methods under 'shadow-state', type Lambda Function, Use proxy, same region, GET function is: Shadow_Status_Check and POST is Shadow_Update. Deploy the API.\
Until now, we have the ability to communicate with our Raspberry Pi via aws services, and we have an API for that.
## Step 4: Create S3
To create a S3 bucket, go to your aws account -> S3 -> Create Bucket, give it a name and keep the defaults.\
We use S3 for 2 purposes: hosting our web page and storing result files.
1. First, let's set S3 to host our web page: create a static web page for your experiment, use the links from the deployed Gateway API to send requests to the Raspberry Pi when needed. Follow [this guide](https://andela.com/insights/how-to-deploy-your-react-app-to-aws-s3/) to make S3 host the page. We used React to create the web page - if you created the page in a different way you don't have to add the deploy script, just upload your html page (or build) to S3 instead. \
Note that our interface supports queue management, since we don't want multiple users to try to conduct an experiment at the same time. If you wish to include that in your page as well - you need to create another lambda function and a GatewayAPI to handle this. The code for the labda function can be found [here](https://github.com/adifalach/RemoteScience/blob/main/remote-science-lambdas/queueAPI.py) - this is a very simple implementation of a queue without timeout, so be careful when using it and make sure you leave the queue before leaving the website.
2. Now, we would like to upload result files from our Raspberry Pi to S3, and allow downloading them via the web page.\
✍🏻 Open again the file you copied in step 2, and change the S3 link to your S3. In the web page - we can get the link to the file from the shadow (because the Pi updates it) and download it from S3.
## Step 5: Connect a Camera to Youtube for livestream
Follow [this guide](https://www.makeuseof.com/tag/live-stream-youtube-raspberry-pi/). We used ffmpeg instead of avconv, you may need to install it on your machine, using [this guide](https://lindevs.com/install-ffmpeg-on-raspberry-pi).\
It is important that you enable embedding of your livestream link in your website - do that by clicking 'edit' on the livestream page and checking the 'allow embedding' checkbox.
✍🏻 Open again the file you copied in step 2, and change the youtube key to yours. Now you can embed the URL in your web page, to display for the users.
## Conclution
Our Project is a POC for conducting an experiment online, you can think of other experiments that can be done remotely and use out architecture to implement it. In this guide you learned how to create such projects, and adjust them to your experiments and devices. 