

# 1. Introduction
## 1.1. Purpose
This document details a mobile application project that aims to determine users’ locations by taking photos indoors. The goal of the project is to enable users to find their locations in large indoor spaces such as shopping malls, hospitals, or schools without getting lost or asking for directions. The purpose of this document is to define the project requirements, constraints, and proposed software functionality. It also outlines the steps and processes necessary for the successful completion of the project. This helps developers, test engineers, project managers, and end-users understand the project’s objectives and expectations. The document is used as a reference throughout the project stages and facilitates continuous monitoring and corrections when needed. It also forms a basis for future maintenance and updates.

## 1.2. Definitions and Acronyms

Deep Learning: A learning method based on neural networks capable of recognizing and learning complex patterns.

Similarity Threshold: The value that determines the similarity ratio between the user’s photo and reference photos.

Indoor Map: A symbolic map showing the layout of an indoor space.

Photo Analysis: The process of extracting features from photos and classifying them using image processing techniques.

# 2. System Overview
## 2.1. Product Perspective 
The project includes a mobile application that analyzes photos taken by users indoors and uses a deep learning model to determine their locations. The application visually represents an indoor map containing the users’ locations. The main features of the application include taking photos, uploading, and viewing results. The application communicates with the server to send photos to the deep learning model and receive results. The server stores the photos in a database and uses them to train new models. 

### 2.1.1. Development Methodology 
The Agile development methodology will be used. It allows the project to be continuously updated and developed based on user feedback. Each sprint involves delivering a piece of software that meets specific requirements. Each sprint includes stages of requirement analysis, design, coding, testing, and evaluation. After each sprint, the functionality, quality, and usability of the software are evaluated and necessary improvements are made. 

## 2.2. User Features
The target audience of our project is the general user base that needs indoor location determination. Users can determine their indoor locations using the application. 

To use the application, users must have the following features: 

They must have a mobile device with an Android operating system. 

They must have an internet connection. 

They must give camera permission to the application.

# 3. System Design

## 3.1. Server Layer

### 3.1.1. Training and Modeling

#### 3.1.1.1. Prepared Dataset

- **Description:** This component hosts the pre-collected and prepared indoor dataset.

#### 3.1.1.2. Trained Model Output

- **Description:** The prepared dataset, which has been through training and modeling processes, stores the outputs of the trained model.

### 3.1.2. Test Application

#### 3.1.2.1. Trained Model

- **Description:** The trained model determines the user's location by classifying the photos received by the server.

#### 3.1.2.2. Map Information

- **Description:** A component containing map information about the user's location.

#### 3.1.3. Server Communication

#### 3.1.3.1. Mobile Application Requests

- **Description:** A component that processes requests from the mobile application and sends the results to the mobile application.

## 3.2. Mobile Application Layer

### 3.2.1. Photo Processing

#### 3.2.1.1. Photo Capture

- **Description:** The mobile application provides the functionality to take a photo to determine the user's indoor location.

#### 3.2.1.2. Resizing

- **Description:** A component that resizes the captured photo to the specified resolution and prepares it for sending to the server.

### 3.2.2. Server Communication

#### 3.2.2.1. Sending Photo to Server

- **Description:** A communication component that sends the photos taken and resized by the mobile application to the server.

#### 3.2.2.2. Processing Results from Server

- **Description:** A component that processes the results received from the server and presents the user with their location and map information.




***

**DFD Diagram**
![WhatsApp Image 2023-12-29 at 22 54 47](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/127906663/05acb249-782e-43ac-a585-aa0b4fbeaf5f)

![WhatsApp Image 2023-12-29 at 22 55 02](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/127906663/ea3c13a0-a318-41ee-b4a7-60fa75fddd17)


***

**Activity Diagram**

![Ekran görüntüsü 2023-12-29 224452](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/147264568/46e5e431-bc0d-4816-9c94-a287f2abafb1)


This activity diagram models the process of the Indoor Location Classification System. When the user opens the mobile application and presses the photo capture button, the captured photo is resized. After the photo submission is approved, the connection is checked by the server and the conformity of the incoming photo is analysed. If an error is found, the application gives an error message. In the absence of an error, the trained model determines the tag of the photo. If the similarity rate of the tag found is 80% or more, the map image compatible with this tag is determined and sent to the application. The user can observe his/her location in this way. If the similarity rate is below 80%, the application gives an error message. 

***

**Sequence Diagram**

![Ekran görüntüsü 2023-12-29 221520](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/147264568/39863b5f-b14b-4126-bc12-fdc638ea2780)

***

**Mobile Application User Interface**

![Ekran görüntüsü 2023-12-29 231308](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/147264568/e68c9f4d-d9e4-483a-b888-ae55b51ebbdf)


***



***




