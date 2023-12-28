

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

***

#1. Introduction
## 1.1. Purpose
## 1.2. Scope
## 1.3. Glossary
## 1.4. Overview of Document
## 1.5. Motivation