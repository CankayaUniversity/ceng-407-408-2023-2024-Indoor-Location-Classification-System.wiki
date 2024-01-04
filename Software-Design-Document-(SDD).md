

# 1. Introduction
## 1.1. Purpose
This document details a mobile application project that aims to determine users’ locations by taking photos indoors. The goal of the project is to enable users to find their locations in large indoor spaces such as shopping malls, hospitals, or schools without getting lost or asking for directions. The purpose of this document is to define the project requirements, constraints, and proposed software functionality. It also outlines the steps and processes necessary for the successful completion of the project. This helps developers, test engineers, project managers, and end-users understand the project’s objectives and expectations. The document is used as a reference throughout the project stages and facilitates continuous monitoring and corrections when needed. It also forms a basis for future maintenance and updates.

## 1.2. Definitions and Acronyms

**Deep Learning:** A learning method based on neural networks capable of recognizing and learning complex patterns.

**Similarity Threshold:** The value that determines the similarity ratio between the user’s photo and reference photos.

**Indoor Map:** A symbolic map showing the layout of an indoor space.

**Photo Analysis:** The process of extracting features from photos and classifying them using image processing techniques.

**HTTP:** Hypertext Transfer Protocol. A standard protocol used for data transmission between web browsers and servers.

**JPG/JPEG:** Joint Photographic Experts Group. An image standard.

**DFD:** Data Flow Diagram. A modeling tool that represents the flow of data and processes in a system using simplified symbols to visualize data input, processing, and output.

**GPS:** Global Positioning System.

**Base64:** A coding scheme that allows binary data to be transmitted and stored in environments that only use ASCII characters. It is commonly used in applications like email, HTTP, FTP, etc., which are designed to transmit text and do not have binary compatibility. With Base64 encoding, every 3 bytes of binary data are encoded into 4 text characters, increasing the data size by approximately 33%.

**JSON:** JavaScript Object Notation. A lightweight, text-based data interchange format.

<br/>

A sample of JSON format and a photo encoded by Base64 format (a text is encoded here, a real photo will be much longer).

![Ekran görüntüsü 2024-01-04 210556](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/123945363/c635d227-853b-4197-b0f3-3f83643075a9)

<p align="center">Figure 1 JSON and Base64 format sample</p>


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
- **Description:** This component hosts a pre-collected and prepared dataset containing photos obtained from indoor environments. The photos are in jpg/jpeg format with a resolution of 512x512 pixels. These photos are classified to represent different indoor environments.

#### 3.1.1.2. Model Training
- **Description:** In this component, photos in the dataset are being processed with machine learning using Python code. The TensorFlow library is being utilized for machine learning. Pre-trained models such as imagenet_v2, EfficientNetB0, EfficientNetB3, and VGG16 are being tested. Since the VGG16 model has demonstrated the highest accuracy, the focus is placed on this particular library. The "weights" variable of VGG16 settings is being configured as "imagenet," and the "trainable" variable is set to "False." Consequently, by avoiding the retraining of the pre-trained model, the aim is to achieve both time efficiency and increased accuracy.

#### 3.1.1.3. Trained Model Output
- **Description:** The prepared dataset, which has been through training and modeling processes, contains the outputs of the trained model. The ".keras" extension file of the trained model contains the architecture and weights of the trained model, while the ".npy" extension file contains the labels and associated features of the classes.

### 3.1.2. Obtaining Output from Trained Model and Matching with Map

#### 3.1.2.1. Sending the Photo to the Trained Model
- **Description:** The server selects the trained model with the GPS data received and determines the user's location by classifying the incoming indoor photo with the trained model. As a result of this process, a class name is extracted from the trained model.

#### 3.1.2.2. Adding Map and Text Information
- **Description:** The indoor plan photo and information message that matching the class name coming out of the trained model are selected.

### 3.1.3. Server Communication

#### 3.1.3.1. Mobile Application Requests
- **Description:** The server processes the GPS and photo data in json format coming from the mobile application and sends it to the necessary code file that will get the output from the trained model.

#### 3.1.3.1.1. Sending Map and Message
- **Description:** The indoor plan photo and message to be sent to the user, determined by the trained model, are sent to the mobile application via the HTTP-based server service. This sending process is done in json format. The map photo is converted to Base64 and added to json.

## 3.2. Mobile Application Layer
- **Description:** We intend to use React Native, Kotlin or Python for the Mobile Application Layer. Because applications that utilise technologies such as React Native, Kotlin or Python provide efficient communication with the server, allowing real-time data updates and seamless interactions. React Native stands out in cross-platform compatibility by providing a consistent experience on Android. Kotlin and Python improve the reliability and performance of server connections with their robust frameworks. Apps prioritise responsive communication, minimising latency and ensuring timely data retrieval. Overall, the favourable characteristics of the Mobile Application Layer in establishing and maintaining connections to the server contribute significantly to the overall efficiency and reliability of mobile applications.

### 3.2.1. Photo Processing

#### 3.2.1.1. Photo Capture
- **Description:** The mobile application provides photo capture functionality for the user to determine their indoor location. The user can follow the steps specified in the application to take a photo that determines their location.

#### 3.2.1.2. Resizing
- **Description:** The captured photo is resized to a resolution of 512x512 pixels for faster transmission to the server.

### 3.2.2. Server Communication

#### 3.2.2.1. Sending Photo to Server
- **Description:** The mobile application sends the captured and resized photo to the server via the HTTP protocol. This sending process is done in json format. The map photo is converted to Base64 and added to json, then the GPS data is added to determine which model the server will get the result from the trained model.

#### 3.2.2.2. Processing Results from Server
- **Description:** It processes the results received from the server and presents the user with message and map information.





# 4. System Modelling


### **4.1 DFD Diagram**
<br/>


**4.1.1 Mobile Application DFD Diagram**
<img width="1500" alt="Mobile Application" align="center" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/123945363/3a4e71e2-8885-4c70-a31d-e1b16d5fc0ac"><p align="center">Figure 2 Mobile Application DFD Diagram</p>



* This diagram explains the operation scheme of the mobile application. First, the user opens the mobile application and encounters an interface with a “Take Photo” button. When this button is pressed, if camera access permission is granted, the camera opens and a shutter button appears. When the user presses this button, they encounter “Upload Photo” or “Retake Photo” buttons. When the “Upload Photo” button is clicked, the image is resized and sent to the server. If the photo fails to upload to the server, an error message is displayed or if the “Retake Photo” button is clicked, it returns to the photo capture screen. If the photo is successfully uploaded to the server, the server sends this photo to the trained model to get the necessary outputs and sends them back to the mobile application. Finally, the data coming to the mobile application is shown to the user as a map photo and an information text.



<br/>**4.1.2 Train The Dataset DFD Diagram**
<img width="1500" alt="Train the Dataset"  src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/123945363/bd0b54e7-14e8-4d65-8e79-36b30ff3ee3e">
<p align="center">Figure 3 Train The Dataset DFD Diagram</p>



* This diagram explains the training phase of the dataset. First, the most suitable training model is selected for the dataset. Then, the dataset is created and divided into 80% for training and 20% for testing. If the test score of the trained model is below 90%, the settings are changed and it is retrained and tested. If the score is above 90%, the model is saved.




### **4.2 Indoor Location Classification System Activity Diagram**
<br/>
<img width="800" alt="Activity Diagram" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/123945363/882a8929-8ea0-403c-9f57-e31a70d1f109">
<p align="center">Figure 4 Activity Diagram</p>



* This activity diagram models the process of the Indoor Location Classification System. When the user opens the mobile application and presses the photo capture button, the captured photo is resized. After the photo submission is approved, the connection is checked by the server and the conformity of the incoming photo is analysed. If an error is found, the application gives an error message. In the absence of an error, the trained model determines the tag of the photo. If the similarity rate of the tag found is 80% or more, the map image compatible with this tag is determined and sent to the application. The user can observe his/her location in this way. If the similarity rate is below 80%, the application gives an error message. 





### **4.3 Indoor Location Classification System Sequence Diagram**
<br/>
<img width="1000" alt="Sequence Diagram" src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/123945363/e54cdf3b-6efc-4968-881f-ec2559ead566">
<p align="center">Figure 5 Sequence Diagram</p>



* This diagram explains the flow of data between layers. When the user opens the application and clicks the “Take Photo” button, the mobile application takes a photo and then sends this photo and a few necessary pieces of information to the server. The server sends this incoming photo to the trained model. After the trained model classifies this photo, it sends the class name back to the server layer. The server layer sends the map photo and information message matching this class name to the mobile application. Finally, the mobile application displays this photo and message to the user.






### **4.4 Mobile Application User Interface**

![Ekran görüntüsü 2023-12-29 231308](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/147264568/e68c9f4d-d9e4-483a-b888-ae55b51ebbdf)
<p align="center">Figure 6 Mobile Application User Interface</p>

* As it can be seen in this Figure 5, we designed the mobile interface to have 4 pages. The home page page, which is our first page, is the page that will be displayed when the user first logs in. When the Where I Am? button is clicked, the photo taken will go to the Take Photo Page, then if the photo taken from the Send Photo Page, which is our 3rd page, is approved, the photo will be sent to the Server and after it is analysed, a map and text will appear on the Show Map Page page, which is our 4th page, showing where you are as a result of the analysis.








