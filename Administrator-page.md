# Admin Page Guide

Welcome to the Admin Page guide. This document will help you understand how to use the admin page and its functionalities. The admin page is restricted to users with specific permissions and is not accessible to general users. Below are the main features provided on the admin page.


## 1. Song Uploader

The **Song Uploader** allows administrators to upload original music files to S3 and update the database.

![Song Uploader](sandbox:/mnt/data/file-toncRsb5v20fRDg1wv4uStJo)

### Usage Steps:
1. **Upload Files**: Click the "Browse files" button or drag and drop files into the upload area.
2. **Upload to S3**: Click the "Upload Files to S3" button to start uploading.

Ensure that the file names are in the format 'Artist Name - Song Title'. Any non-WAV files will be converted to `.wav` format before uploading.


## 2. Voice Uploader

The **Voice Uploader** allows administrators to manually upload user voices to the server. 

![Voice Uploader](sandbox:/mnt/data/file-r4oZKaj2MyaT1WNBSpvOFWh9)

### Usage Steps:
1. **Upload Voice Files**: Click the "Browse files" button or drag and drop voice files into the upload area.
2. **Select Account**: Choose the user account for which you are uploading the voice.
3. **Enter Voice Name**: Provide a name for the voice.
4. **Validate and Upload**: Confirm the information and click the "Validate and upload to S3" button.


## 3. UVR Inference

The **UVR Inference** page allows you to run the UVR model on songs that have been added to the original song list but have not been processed to separate vocals and backing tracks (MR) yet.

![UVR Inference](sandbox:/mnt/data/file-C7I9VOjYfCMYbFO4627OFWbI)

### Usage Steps:
1. **Original Song Table**: View the table displaying information about original songs and their separation status.
2. **UVR Status Table**: Check the completion or in-progress status of UVR inference.
3. **Send UVR Request**: If the endpoint is operational, send a UVR inference request for a selected song.

## 4. RVC Train

The **RVC Training** page allows administrators to monitor the progress of RVC training and send training requests.

![RVC Train](sandbox:/mnt/data/file-fkj6OgQoVrLSepcTmynsaYiP)

### Usage Steps:
1. **Monitor Training Status**: View the current RVC training status in the table.
2. **Send Training Request**: Select a user and a voice to send an RVC training request.


## 5. RVC Inference

The **RVC Inference** page allows administrators to send arbitrary RVC inference requests under specific user accounts.

![RVC Inference](sandbox:/mnt/data/file-s5dHsd1cPmGoxTxN5TCu7XBS)

### Usage Steps:
1. **Select User**: Choose a user from the dropdown list.
2. **Select Trained Voice**: Choose a trained voice for the selected user.
3. **Select Song**: Choose a song that has been processed by UVR.
4. **Send Inference Request**: Click the "Send RVC Inference Request" button if the endpoint is operational.


## 6. Merge Vocal & MR

The **Merge Handler** allows administrators to merge inference results from RVC with MR from the original song.

![Merge Handler](sandbox:/mnt/data/file-LhSvzuhKOx9TY9VoAbXk74jc)

### Usage Steps:
1. **Select User**: Choose a user from the dropdown list.
2. **Select Inference Result**: Choose an inference result to merge.
3. **Merge**: Click the "Merge" button to start the merge process.


This guide provides a comprehensive overview of the functionalities available on the Singtome admin page. Follow the steps for each feature to effectively manage and utilize the provided tools. If you encounter any issues, refer to the troubleshooting section or contact support for assistance.
