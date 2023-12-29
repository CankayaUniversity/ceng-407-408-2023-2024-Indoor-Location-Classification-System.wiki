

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

![fe4e2c1f-5975-4d98-83c3-ad5092c87c7b](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/147264568/d68d6563-9d1e-4b6a-97ed-b6e43c594f91)

![aed1cb6d-59cb-43f0-bc9e-9e724d52cd8f](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/147264568/0cd59f3e-1445-42bc-80c8-c4c76b4ddfb3)

![ff2e6397-0003-4622-bc90-71ddf4601a15](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/147264568/67781070-ad92-4639-a644-7f1b75bf7e6b)


***

**Activity Diagram**

![Ekran görüntüsü 2023-12-29 221412](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/147264568/91e299dc-2854-4c11-a6f3-3159d784d505)

***

**Sequence Diagram**

![Ekran görüntüsü 2023-12-29 221520](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/147264568/39863b5f-b14b-4126-bc12-fdc638ea2780)

***

**Mobile Application User Interface**

![Ekran görüntüsü 2023-12-29 221920](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/147264568/819f4938-9395-4124-ad54-ae31465c2075)

![Ekran görüntüsü 2023-12-29 221931](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/147264568/f96aa931-7824-4fb8-be1d-1b88389ddcaa)


***



***




