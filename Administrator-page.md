# Admin Page Guide

<img alt="image" src="https://github.com/Singing-voice-conversion/Overview/assets/91870042/2547bd63-06bd-4cb0-acce-0a44594883e6">

<br><br>

Welcome to the **Admin Page guide**. This document will help you understand how to use the admin page and its functionalities. The admin page is restricted to users with specific permissions and is not accessible to general users. Below are the main features provided on the admin page.

<br>

## Table of Contents

- [1. Song Uploader](#1-song-uploader)
- [2. Voice Uploader](#2-voice-uploader)
- [3. UVR Inference](#3-uvr-inference)
- [4. RVC Train](#4-rvc-train)
- [5. RVC Inference](#5-rvc-inference)
- [6. Merge Vocal & MR](#6-merge-vocal--mr)

<br>

## 1. Song Uploader

![image](https://github.com/Singing-voice-conversion/Overview/assets/91870042/10b66842-7280-418a-970b-eeb4991ec617)


The **Song Uploader** allows administrators to upload original music files to S3 and update the database.

### Usage Steps:
1. **Upload Files**: Click the "Browse files" button or drag and drop files into the upload area.
2. **Upload to S3**: Click the "Upload Files to S3" button to start uploading.

Ensure that the file names are in the format 'Artist Name - Song Title'. Any non-WAV files will be converted to `.wav` format before uploading.

<br>

## 2. Voice Uploader

![Voice Uploader](https://github.com/Singing-voice-conversion/Overview/assets/91870042/2440714b-ac1c-4bb0-815a-04bb6dbe67f3)


The **Voice Uploader** allows administrators to manually upload user voices to the server. 


### Usage Steps:
1. **Upload Voice Files**: Click the "Browse files" button or drag and drop voice files into the upload area.
2. **Select Account**: Choose the user account for which you are uploading the voice.
3. **Enter Voice Name**: Provide a name for the voice.
4. **Validate and Upload**: Confirm the information and click the "Validate and upload to S3" button.

<br>

## 3. UVR Inference

![UVR Inference](https://github.com/Singing-voice-conversion/Overview/assets/91870042/f2da0951-f610-4906-8234-7abef0b8fb6b)

The **UVR Inference** page allows you to run the UVR model on songs that have been added to the original song list but have not been processed to separate vocals and backing tracks (MR) yet.

### Usage Steps:
1. **Original Song Table**: View the table displaying information about original songs and their separation status.
2. **UVR Status Table**: Check the completion or in-progress status of UVR inference.
3. **Send UVR Request**: If the endpoint is operational, send a UVR inference request for a selected song.

### 🚨 WARNING:

![image](https://github.com/Singing-voice-conversion/Overview/assets/91870042/e319ed9b-4431-4495-9891-f0424a45cd32)

If the endpoint for inference is not running, it is not possible to send inference requests. Follow the instructions displayed to ensure that the endpoint for inference is created. Please verify that the AWS SageMaker endpoint is operational.

<br>

## 4. RVC Train

![image](https://github.com/Singing-voice-conversion/Overview/assets/91870042/8a68883f-5c5b-487c-91fa-c58cc501f0a5)

The **RVC Training** page allows administrators to monitor the progress of RVC training and send training requests.


### Usage Steps:
1. **Monitor Training Status**: View the current RVC training status in the table.
2. **Send Training Request**: Select a user and a voice to send an RVC training request.

<br>

## 5. RVC Inference

![image](https://github.com/Singing-voice-conversion/Overview/assets/91870042/bb28cd74-12cb-4ad7-b166-6edefdbd50e5)

The **RVC Inference** page allows administrators to send arbitrary RVC inference requests under specific user accounts.


### Usage Steps:
1. **Select User**: Choose a user from the dropdown list.
2. **Select Trained Voice**: Choose a trained voice for the selected user.
3. **Select Song**: Choose a song that has been processed by UVR.
4. **Send Inference Request**: Click the "Send RVC Inference Request" button if the endpoint is operational.

<br>

## 6. Merge Vocal & MR

![image](https://github.com/Singing-voice-conversion/Overview/assets/91870042/fcfff524-18aa-48e2-a4b2-c01e97ad5ae3)


The **Merge Handler** allows administrators to merge inference results from RVC with MR from the original song.


### Usage Steps:
1. **Select User**: Choose a user from the dropdown list.
2. **Select Inference Result**: Choose an inference result to merge.
3. **Merge**: Click the "Merge" button to start the merge process.

<br>

This guide provides a comprehensive overview of the functionalities available on the Singtome admin page. Follow the steps for each feature to effectively manage and utilize the provided tools. If you encounter any issues, refer to the troubleshooting section or contact support for assistance.
