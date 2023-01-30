# Recreating Remote Science - WIP
## Overview
Here is a step by step guide to recreate a Remote Science project.\
Before following this guide, please read about the required [system architecture](https://github.com/adifalach/RemoteScience#system-architechture). When you create a new project for a different experiment your architecture should not change, except you will need to make a few adjustments to fit the new experiment - since the physical system and the parameters for the experiment would be different. This mainly means to update the code for the arduino (that runs the experiment), and change the parameters through the flow of the data. Along the guide, we mark with ✍🏻 steps where you need to make such changes in our code.
### What you need to complete this guide:
1. An experiment system for the experiment you want to conduct, with the relevant code to start and end an experiment.
2. A Raspberry Pi 4
3. An aws accounnt
## Step 1: Connect the Arduino to Raspberry Pi
The arduino controller should be able to control the motors and sensors in your experiment, and support start and end for an experiment.\
✍🏻 Now, we would like it to receive the commands from the Raspberry Pi - to do this, copy the code from [link to our code], and adjust it to parse your parameters and call your functions for your experiment.
## Step 2: Configure the Raspberry Pi
1. First, in order to enable communication between the Raspberry Pi to our amazon services, you need to register the Raspberry Pi as a "thing" in aws IoT Core. Go to your aws account, open IoT Core and follow [this guide](https://docs.aws.amazon.com/iot/latest/developerguide/create-iot-resources.html). Keep the certificate files from this step.
2. Next, copy the code from [put here a link to the raspberry code ] to your Raspberry Pi.\
This code does a few things:
* ✍🏻 Manage the communication with aws services - receiving commands from the user (start/stop experiment) and updating when an experiment is completed. In order for this to work, you will need to change the certificates in the code to those you downloaded in the previous step, and update the parameters (every command that uses them) to match the parameters in your experiment.
* ✍🏻 Pass commands to the arduino, receive data and parse it - here you will need to update the parameters as well.
* Upload the results file to S3 - leave it for now, we will come back to fix this later (see step 4).
* Livestream the experiment to youtube live - leave it for now, we will come back to fix this later (see step 5).
## Step 3: 
