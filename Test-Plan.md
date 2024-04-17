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
