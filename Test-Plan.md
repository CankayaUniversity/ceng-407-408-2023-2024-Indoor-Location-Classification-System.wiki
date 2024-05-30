# 1. Introduction

## 1.1 Version Control
|Version No| Description of Change|Date|
|:---:|:---:|:---:|
|1.0|First Version|April 4, 2024|


## 1.2 Overview

The project involves a mobile application that analyzes photos taken by users indoors using a deep learning model to determine their locations. The application visually represents an indoor map containing the users' locations. Key features of the application include taking photos, uploading them, and viewing results. The application communicates with the server to send photos to the deep learning model and receive results. The server stores the photos in a database and utilizes them for training new models.

## 1.3 Scope

The project involves a mobile application that analyzes photos taken by users indoors using a deep learning model to determine their locations.
The application visually represents an indoor map containing the users' locations.

## 1.4 Terminology
|Acronym|Definition|
|:---:|:---:|
|SRS|Software Requirement Specification|
|SDD|Software Design Document|
|UI|User Interface|
|TM|Trained Model|
|TP|Test Photo|
|DS|Data Set|
|MA|Mobile Application|

***

# 2. Features To Be Tested
### UI
Taking photos with various devices and testing the application across various devices while looking for potential UI bugs.

### TM and TP
A few things need to be tested, like how accurately dark, distorted, and blurry photos are.

### MA
Increasing the speed at which data is received by the microservice and trying to accelerate the result.

### DS
Trying to improve accuracy on the data set by applying various photo processing techniques.

***

# 3. Features Not To Be Tested

***

# 4. Item Pass/Fail Criteria
### Photo Analysis

Pass Criteria: The application should successfully analyze photos taken by users indoors and accurately determine the location where the photo was taken.

Fail Criteria: If the application produces incorrect or misleading results during photo analysis, this criterion will fail.

### Server Communication

Pass Criteria: The application should be able to seamlessly send photos to the server and retrieve results from the deep learning model.

Fail Criteria: If there are interruptions or delays in communication with the server, this criterion will fail.

### Model Training

Pass Criteria: The server should be able to securely store the uploaded photos and utilize them for training new deep learning models.

Fail Criteria: If the photos get lost on the server, there are access issues, or failures occur during the training of new models, this criterion will fail.

## 4.1 Exit Criteria

* 100% of the test cases executed.
* 90% of the test cases passed.

***

# 5. References
[1] CENG408_Group2_SRS, December 12, 2023. Available: [https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/wiki/Software-Requirement-Specification(SRS)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/wiki/Software-Requirement-Specification(SRS))

[2] CENG408_Group2_SDD, December 31, 2023. Available: [https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/wiki/Software-Design-Document-(SDD)](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/wiki/Software-Design-Document-(SDD))

***

# 6. Test Design Specifications

### 6.1 UI Interactions of the Application

#### 6.1.1 Subfeatures to be tested

##### 6.1.1.1 Where I am Button (UI.WIA)
Transitions from the Home Page to the photo capture page.

##### 6.1.1.2 Take Photo Button (UI.TP)
Allows users to capture a photo on the photo capture page.

##### 6.1.1.3 Gallery Button (UI.GB)
Enables users to select a photo from the gallery on the photo capture page.

##### 6.1.1.4 Retake Photo Button (UI.RP)
Returns to the photo capture page if the captured photo is not satisfactory.

##### 6.1.1.5 Find Where I am Button (UI.FWIA)
Sends the captured photo to the model via microservice to determine its location and displays the result on the Send Photo Page.

##### 6.1.1.6 Take New Photo Button (UI.TNP)
Redirects to the photo capture page for capturing a new photo on the Show Map Page.

### 6.1.2 Test Cases

| TC ID    | Priority | Scenario Description                                                  |
|----------|----------|----------------------------------------------------------------------|
| UI.WIA.01| M        | Verify the transition from Home Page to photo capture page via "Where I am" button. |
| UI.TP.01 | H        | Capture a photo using the "Take Photo" button on the photo capture page. |
| UI.GB.01 | M        | Select a photo from the gallery using the "Gallery" button on the photo capture page. |
| UI.RP.01 | L        | Return to the photo capture page from the Send Photo Page using "Retake Photo" button. |
| UI.FWIA.01 | H      | Send the captured photo to the model and display the result using "Find Where I am" button on the Send Photo Page. |
| UI.TNP.01 | M        | Redirect to the photo capture page for capturing a new photo using "Take New Photo" button on the Show Map Page. |

### 6.2 Test Model(TM) and Test Photo(TP) Validation

#### 6.2.1 Subfeatures to be tested

##### 6.2.1.1 Dark Photo Accuracy (TM.DP)
Test the accuracy of the model when analyzing dark photos.

##### 6.2.1.2 Distorted Photo Accuracy (TM.DsP)
Test the accuracy of the model when analyzing distorted photos.

##### 6.2.1.3 Blurry Photo Accuracy (TM.BP)
Test the accuracy of the model when analyzing blurry photos.

##### 6.2.1.4 Photo Integrity (TP.PI)
Ensure the model's ability to handle and validate different photo qualities before processing.

### 6.2.2 Test Cases

| TC ID     | Priority | Scenario Description                                                             |
|-----------|----------|---------------------------------------------------------------------------------|
| TM.DP.01  | H        | Analyze a dark photo and validate the model's accuracy.                           |
| TM.DsP.01 | M        | Analyze a distorted photo and validate the model's accuracy.                      |
| TM.BP.01  | L        | Analyze a blurry photo and validate the model's accuracy.                          |
| TP.PI.01  | M        | Validate the model's ability to handle and validate different photo qualities.    |

### 6.3 Mobile Application (MA)

#### 6.3.1 Subfeatures to be tested

##### 6.3.1.1 Microservice Data Reception Speed (MA.DRS)
Test the speed at which data is received by the microservice from the mobile application.

##### 6.3.1.2 Result Acceleration (MA.RA)
Try to accelerate the result processing time by optimizing the communication between the mobile application and the microservice.

### 6.3.2 Test Cases

| TC ID     | Priority | Scenario Description                                                                   |
|-----------|----------|----------------------------------------------------------------------------------------|
| MA.DRS.01 | H        | Measure and validate the data reception speed by the microservice from the mobile application. |
| MA.RA.01  | M        | Test the optimization techniques to accelerate the result processing time.              |

### 6.4 Data Set (DS)

#### 6.4.1 Subfeatures to be tested

##### 6.4.1.1 Photo Processing Techniques (DS.PPT)
Test the application's ability to improve accuracy on the data set by applying various photo processing techniques.

### 6.4.2 Test Cases

| TC ID      | Priority | Scenario Description                                                                   |
|------------|----------|----------------------------------------------------------------------------------------|
| DS.PPT.01  | H        | Apply photo processing techniques to improve accuracy on the data set and validate the results. |



***

# 7. Detailed Test Cases

### 7.1 UI Interactions of the Application

#### 7.1.1 Where I am Button (UI.WIA)

| TC_ID   | UI.WIA.01 |
|---------|-----------|
| Purpose | Verify the transition from Home Page to photo capture page via "Where I am" button. |
| Requirements | User must be logged in. |
| Priority | Medium |
| Estimated Time Needed | 10 Seconds |
| Dependency | Login into application test cases should pass. |
| Setup | Application must be provided. |
|Procedure | 1. Launch the application and log in successfully.|
|  |2. Navigate to the Home Page.|
|  |3. Click on the "Where I am" button.|
|  |4. Observe the transition to the photo capture page.|
|Expected Result|  The application should smoothly transition from the Home Page to the photo capture page upon clicking the "Where I am" button.|
|Cleanup:|Close the application.|

#### 7.1.2 Take Photo Button (UI.TP)

| TC_ID   | UI.TP.01 |
|---------|-----------|
| Purpose | Verify the functionality of the "Take Photo" button. |
| Requirements | User must be on the photo capture page. |
| Priority | High |
| Estimated Time Needed | 30 Seconds |
| Dependency | None |
| Setup | User must have access to a device with a camera. |
| Procedure | 1. Navigate to the photo capture page.|
|  |2. Click on the "Take Photo" button.|
|  |3. Capture a photo using the device's camera.|
|Expected Result|  After clicking the button, the device's camera should activate, allowing the user to capture a photo.|
|Cleanup:|None.|

#### 7.1.3 Gallery Button (UI.GB)

| TC_ID   | UI.GB.01 |
|---------|-----------|
| Purpose | Verify the functionality of the "Gallery" button. |
| Requirements | User must be on the photo capture page. |
| Priority | High |
| Estimated Time Needed | 30 Seconds |
| Dependency | None |
| Setup | User must have access to a device with a photo gallery. |
| Procedure | 1. Navigate to the photo capture page.|
|  |2. Click on the "Gallery" button.|
|  |3. Select a photo from the device's gallery.|
|Expected Result|  After clicking the button, the user should be able to select a photo from the device's gallery.|
|Cleanup:|None.|

#### 7.1.4 Retake Photo Button (UI.RP)

| TC_ID   | UI.RP.01 |
|---------|-----------|
| Purpose | Verify the functionality of the "Retake Photo" button. |
| Requirements | User must be on the photo capture page. |
| Priority | High |
| Estimated Time Needed | 10 Seconds |
| Dependency | A photo must have been captured previously. |
| Setup | User must have captured a photo. |
| Procedure | 1. Navigate to the photo capture page.|
|  |2. Click on the "Retake Photo" button.|
|Expected Result|  After clicking the button, the device's camera should activate, allowing the user to capture a new photo.|
|Cleanup:|None.|

#### 7.1.5 Find Where I am Button (UI.FWIA)

| TC_ID   | UI.FWIA.01 |
|---------|-----------|
| Purpose | Verify the functionality of the "Find Where I am" button. |
| Requirements | User must be on the Send Photo Page. |
| Priority | High |
| Estimated Time Needed | 30 Seconds |
| Dependency | A photo must have been captured and sent. |
| Setup | User must have captured and sent a photo. |
| Procedure | 1. Navigate to the Send Photo Page.|
|  |2. Click on the "Find Where I am" button.|
|Expected Result|  After clicking the button, the system should send the captured photo to the model via microservice to determine its location. The result should be displayed on the page.|
|Cleanup:|None.|

#### 7.1.6 Take New Photo Button (UI.TNP)

| TC_ID   | UI.TNP.01 |
|---------|-----------|
| Purpose | Verify the functionality of the "Take New Photo" button. |
| Requirements | User must be on the Show Map Page. |
| Priority | High |
| Estimated Time Needed | 10 Seconds |
| Dependency | None |
| Setup | User must be on the Show Map Page. |
| Procedure | 1. Navigate to the Show Map Page.|
|  |2. Click on the "Take New Photo" button.|
|Expected Result|  After clicking the button, the device's camera should activate, allowing the user to capture a new photo.|
|Cleanup:|None.|

### 7.2 Test Model(TM) and Test Photo(TP) Validation

#### 7.2.1 Dark Photo Accuracy (TM.DP)

| TC_ID   | TM.DP.01 |
|---------|-----------|
| Purpose | Test the accuracy of the model when analyzing dark photos. |
| Requirements | Dark photos must be provided for testing. |
| Priority | High |
| Estimated Time Needed | 1 Minute |
| Dependency | None |
| Setup | Dark photos must be prepared for testing. |
| Procedure | 1. Provide dark photos to the model.|
|  |2. Analyze the results provided by the model.|
|Expected Result|  The model should accurately analyze and provide results for dark photos.|
|Cleanup:|None.|

#### 7.2.2 Distorted Photo Accuracy (TM.DsP)

| TC_ID   | TM.DsP.01 |
|---------|-----------|
| Purpose | Test the accuracy of the model when analyzing distorted photos. |
| Requirements | Distorted photos must be provided for testing. |
| Priority | High |
| Estimated Time Needed | 1 Minute |
| Dependency | None |
| Setup | Distorted photos must be prepared for testing. |
| Procedure | 1. Provide distorted photos to the model.|
|  |2. Analyze the results provided by the model.|
|Expected Result|  The model should accurately analyze and provide results for distorted photos.|
|Cleanup:|None.|

#### 7.2.3 Blurry Photo Accuracy (TM.BP)

| TC_ID   | TM.BP.01 |
|---------|-----------|
| Purpose | Test the accuracy of the model when analyzing blurry photos. |
| Requirements | Blurry photos must be provided for testing. |
| Priority | High |
| Estimated Time Needed | 1 Minute |
| Dependency | None |
| Setup | Blurry photos must be prepared for testing. |
| Procedure | 1. Provide blurry photos to the model.|
|  |2. Analyze the results provided by the model.|
|Expected Result|  The model should accurately analyze and provide results for blurry photos.|
|Cleanup:|None.|

#### 7.2.4 Photo Integrity (TP.PI)

| TC_ID   | TP.PI.01 |
|---------|-----------|
| Purpose | Ensure the model's ability to handle and validate different photo qualities before processing. |
| Requirements | Photos with varying qualities must be provided for testing. |
| Priority | High |
| Estimated Time Needed | 1 Minute |
| Dependency | None |
| Setup | Photos with varying qualities must be prepared for testing. |
| Procedure | 1. Provide photos with different qualities to the model.|
|  |2. Verify the model's ability to handle and validate the photos before processing.|
|Expected Result|  The model should appropriately handle and validate photos with different qualities before processing them.|
|Cleanup:|None.|

### 7.3 Mobile Application (MA)

#### 7.3.1 Microservice Data Reception Speed (MA.DRS)

| TC_ID   | MA.DRS.01 |
|---------|-----------|
| Purpose | Test the speed at which data is received by the microservice from the mobile application. |
| Requirements | Mobile application and microservice must be set up and connected. |
| Priority | High |
| Estimated Time Needed | 10 Seconds |
| Dependency | None |
| Setup | Ensure the mobile application is sending data to the microservice. |
| Procedure | 1. Send data from the mobile application to the microservice.|
|  |2. Measure the time taken for the microservice to receive the data.|
|Expected Result|  The microservice should receive the data from the mobile application within an acceptable time frame.|
|Cleanup:|None.|

#### 7.3.2 Result Acceleration (MA.RA)

| TC_ID   | MA.RA.01 |
|---------|-----------|
| Purpose | Try to accelerate the result processing time by optimizing the communication between the mobile application and the microservice. |
| Requirements | Mobile application and microservice must be set up and connected. |
| Priority | High |
| Estimated Time Needed | 10 Seconds |
| Dependency | None |
| Setup | Ensure the mobile application is configured to communicate with the microservice. |
| Procedure | 1. Identify areas for optimization in the communication process between the mobile application and the microservice.|
|  |2. Implement optimization techniques such as reducing network latency or compressing data.|
|  |3. Test the result processing time after optimization.|
|Expected Result|  The result processing time should be reduced compared to the initial setup, indicating successful acceleration.|
|Cleanup:|None.|

### 7.4 Data Set (DS)

#### 7.4.1 Photo Processing Techniques (DS.PPT)

| TC_ID   | DS.PPT.01 |
|---------|-----------|
| Purpose | Test the application's ability to improve accuracy on the data set by applying various photo processing techniques. |
| Requirements | Dataset with photos, photo processing techniques. |
| Priority | High |
| Estimated Time Needed | Variable |
| Dependency | Dataset with photos, access to photo processing techniques. |
| Setup | Ensure the dataset with photos and required photo processing techniques are available. |
| Procedure | 1. Select a subset of photos from the dataset for testing.|
|  |2. Apply various photo processing techniques such as sharpening, noise reduction, and contrast adjustment to the selected photos.|
|  |3. Analyze the accuracy of the application's results before and after applying the processing techniques.|
|Expected Result|  The application should demonstrate an improvement in accuracy on the selected subset of photos after applying the photo processing techniques.|
|Cleanup:|None.|



# 8. Test Results

| TC_ID     | Result | Priority | Explanation                                                                                      |
|-----------|--------|----------|--------------------------------------------------------------------------------------------------|
| UI.WIA.01 | Pass   | M        | The application smoothly transitions from the Home Page to the photo capture page upon clicking the "Where I am" button.   |
| UI.TP.01  | Pass   | H        | The device's camera activates, allowing the user to capture a photo upon clicking the "Take Photo" button.                  |
| UI.GB.01  | Pass   | H        | The user can select a photo from the device's gallery upon clicking the "Gallery" button.                                     |
| UI.RP.01  | Pass   | H        | The device's camera activates, allowing the user to capture a new photo upon clicking the "Retake Photo" button.            |
| UI.FWIA.01| Pass   | H        | The system sends the captured photo to the model via microservice to determine its location, displaying the result on the page.|
| UI.TNP.01 | Pass   | H        | The device's camera activates, allowing the user to capture a new photo upon clicking the "Take New Photo" button.           |
| TM.DP.01  | Pass   | H        | The model accurately analyzes and provides results for dark photos.                                                         |
| TM.DsP.01 | Pass   | H        | The model accurately analyzes and provides results for distorted photos.                                                     |
| TM.BP.01  | Pass   | H        | The model accurately analyzes and provides results for blurry photos.                                                        |
| TP.PI.01  | Pass   | H        | The model appropriately handles and validates photos with different qualities before processing them.                        |
| MA.DRS.01 | Pass   | H        | The microservice receives the data from the mobile application within an acceptable time frame.                              |
| MA.RA.01  | Pass   | H        | The result processing time is reduced compared to the initial setup, indicating successful acceleration.                      |
| DS.PPT.01 | Pass   | H        | The application demonstrates an improvement in accuracy on the selected subset of photos after applying the photo processing techniques. |


