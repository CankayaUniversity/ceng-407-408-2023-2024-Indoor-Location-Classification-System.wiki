

# 1. Introduction
## 1.1. Purpose
The purpose of this Software Design Document (SDD) is to provide a comprehensive overview of the design aspects of the Indoor Location Determination project. It outlines the architectural structure, system components, and design considerations necessary for the successful implementation of the application.

## 1.2. Definitions and Acronyms
SDD: Software Design Document

UI: User Interface

# 2. System Overview
This section provides a high-level overview of the Indoor Location Determination system, describing its main features, functionalities, and the overall context within which it operates.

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




