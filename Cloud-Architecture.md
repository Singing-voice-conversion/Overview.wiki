# 🌐 Backend Cloud Architecture Overview

> **_This project leverages Amazon Web Services (AWS) for its entire pipeline._**  

<br>

👇🏻 Here is the detailed configuration:

<div align="center">
    <img width="100%" alt="image" src="https://github.com/Singing-voice-conversion/Overview/assets/91870042/a10cb430-25b6-43e8-ab76-a748dfb87cb0">
</div>

<br>

## 🧠 AWS SageMaker
We use AWS SageMaker for model training and inference deployment. The models UVR, RVC_Train, and RVC_Inference are encapsulated as image files and instantiated within SageMaker. Endpoints created in SageMaker handle each request to execute the respective models.

<br>

## 📦 AWS S3
AWS S3 Buckets serve as the primary storage space for the project. They are used for uploading user voice files and storing training and inference results of the models.

<br>

## 🌀 AWS Lambda
AWS Lambda functions as the intermediary, executing the necessary models (RVC or UVR) upon requests from API Gateway or S3 Bucket triggers. For instance, when a user uploads an audio file, Lambda first searches S3 for any trained results with the file ID. If none exist, it triggers the appropriate SageMaker model (UVR).

<br>

## 🗄️ AWS RDS (MySQL DB)
AWS RDS is used as the relational database to manage all data, including user information, original audio files, and trained audio data.

<br>

## 🖥️ AWS EC2
EC2 instances are utilized for basic user applications and RDS connections. They handle tasks such as user registration, login requests, and listing audio files.

<br>

## 🛠️ Backend Implementation
- **SpringBoot & FastAPI** is used to implement the backend that handles basic user requests.
- **Flask** is used for the endpoints in SageMaker, receiving requests from API Gateway.

<br>

> This architecture aims to provide an efficient and flexible service.

<br>

## Detailed Architecture Components

<div align="center">

<img width="822" alt="image" src="https://github.com/Singing-voice-conversion/Overview/assets/91870042/401170bd-6aba-47e0-bea8-51f19fc5d945">

</div>

### 1. AWS SageMaker
- **Purpose**: Model training and inference
- **Models Used**: UVR, RVC_Train, RVC_Inference
- **Endpoint**: Executes models based on requests
- **Functionality**: Creates endpoints for UVR, RVC_Train, and RVC_Inference models which are invoked by Lambda functions as needed.

### 2. AWS S3
- **Purpose**: Primary storage
- **Uses**: User file uploads, storing model results
- **Functionality**: Acts as the central storage where users' original songs and voice files are uploaded. It also stores the results of the models processed by SageMaker.

### 3. AWS Lambda
- **Purpose**: Middleware for model execution
- **Triggers**: API Gateway, S3 Bucket
- **Functionality**: Executes SageMaker models if no existing trained results are found. Specific Lambdas are designated for UVR, RVC_Train, and RVC_Inference tasks.

### 4. AWS RDS
- **Database**: MySQL
- **Purpose**: Manage user data, audio file information
- **Functionality**: Stores user data, original audio file information, and trained audio data, which can be accessed by the EC2 instances for processing requests.

### 5. AWS EC2

- **Purpose**: Basic application hosting, RDS connection
- **Functions**: User registration, login, audio file listing
- **Functionality**: EC2 instances handle API requests from the client app, interact with RDS for data retrieval and updates, and communicate with Lambda for model execution if needed.
