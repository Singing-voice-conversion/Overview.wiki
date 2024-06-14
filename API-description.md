# **API Documentation for Sing-To-Me Backend Services**

This document provides detailed information about the API endpoints available for interacting with the Sing-To-Me backend services. These APIs allow users to manage and interact with voice and AI cover song functionalities.

<br>

## **Table of Contents**

1. [Swagger Page](#1-swagger-page)
2. [Screen Composition](#2-screen-composition)
   - [Folder Structure](#21-folder-structure)
3. [API Documentation](#3-api-documentation)
   - [AI Cover Song API](#-ai-cover-song-api)
   - [Voice API](#-voice-api)
   - [User API](#-user-api)

<br>

## **1. Swagger Page**
![Swagger Page Screenshot](https://github.com/Singing-voice-conversion/Backend/assets/24919880/2c70592d-79f7-40f4-b10b-a22270d7b9b7)

- **🎤 Voice API**: Manages all requests related to the Voice List (Create, Read, Update, Delete).
- **🎶 AI Cover Song API**: Manages all requests related to the AI Cover Song List (Create, Read, Update, Delete) and checks the status of the RVC model.

<br>

## **2. Screen Composition**

### **2.1 Folder Structure**

```text
domain/
├── config/
├── controller/
│   ├── UserController.java
│   ├── UvrStatusController.java
│   ├── ...
├── entity/
│   ├── User.java
│   ├── UvrStatus.java
│   ├── ...
├── repository/
│   ├── UserRepository.java
│   ├── VoiceRepository.java
│   ├── ...
├── jwt/
├── service/
```

The project's folder structure is organized according to the MVC pattern of Spring Boot, with each domain having its own Models, Controllers, and Services.

<br>

## **3. API Documentation**

This section details the API endpoints available for interacting with the Sing-To-Me backend services. The APIs allow users to manage and interact with voice and AI cover song functionalities.

### **🎶 AI Cover Song API**

| **Endpoint** | **Method** | **Description** |
|:---:|:---:|:---:|
| `/convertedsong/list` | `GET` | Retrieves a list of all converted songs. |
| `/convertedsong/list/{user_id}` | `GET` | Retrieves a list of songs converted by a specific user. |
| `/convertedsong/likes/{user_id}/{converted_id}` | `POST` | Adds or removes a like from a converted song by the specified user. |
| `/convertedsong/playCount` | `GET` | Retrieves a paginated list of songs sorted by play count. |
| `/convertedsong/top10` | `GET` | Retrieves a list of the top 10 converted songs by play count. |
| `/convertedsong/{converted_id}` | `POST` | Increments the play count each time a converted song is played. |

### **🎤 Voice API**

| **Endpoint** | **Method** | **Description** |
|:---:|:---:|:---:|
| `/voice/list/{user_id}` | `GET` | Retrieves a list of voices created by a specific user. |
| `/voice/likes/{user_id}/{voice_id}` | `POST` | Adds or removes a like from a voice by the specified user. |

### **👤 User API**

| **Endpoint** | **Method** | **Description** |
|:---:|:---:|:---:|
| `/login` | `POST` | Authenticates a user with their email and password. |


<br>

---

_Author: HeeChang Chung_  
_Last modified: June 14. 2024_