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
## 6.1 
### 6.1.1 Subfeatures to be tested
### 6.2.2 Test Cases

***

# 7. Detailed Test Cases
