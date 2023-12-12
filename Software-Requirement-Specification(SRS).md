### 1. INTRODUCTION  


**1.1. Purpose** 

This document details a mobile application project aiming to determine users' locations through photos taken indoors. The project's goal is to enable users to easily find their whereabouts in large indoor spaces, such as shopping malls, hospitals, or schools, without getting lost or asking for directions. The purpose of this document is to define the project's requirements, constraints, and proposed software functionality. It outlines the necessary steps and processes for the successful completion of the project, assisting all stakeholders – developers, test engineers, project managers, and end-users – in understanding the project's goals and expectations. The document serves as a reference throughout the project's stages, facilitating continuous monitoring and corrections when needed. Additionally, it establishes a foundation for future maintenance and updates.

**1.2. Scope** 

Our project is a mobile application that aims to determine users' locations through photos taken indoors. The application offers users the following functions and features:

• After downloading the application, users can take a photo of their location and upload it to the application. The app sends the photo to the server, and the server compares the photo to its pre-trained models. If the photo is similar to existing models to a certain extent or more, the application shows the user its location. This offers an alternative to inadequate floor plan maps and provides users with a quick and effective solution.

• The application, while analyzing the photos taken by users, resizes the dimensions of the photos to a specific size. The new size ensures both fast internet transmission and a sufficient level of detail. The deep learning stage is performed on the server for performance reasons. This allows users to obtain quick and accurate results. The server stores the photos in the database and uses them to train new models when needed. This ensures that the application remains continuously updated and adaptable to new locations.

The limitations, assumptions, and dependencies of our project are as follows:

• The project will only be developed for mobile devices with the Android operating system. iOS or other operating systems will not be supported.

• The project will exclusively operate indoors. Results may not be accurate in outdoor or poorly lit environments.

• The project requires users to have an internet connection; otherwise, the application will not function.

• Users must grant camera permission for the application to work.

• User registration and login are mandatory for using the application.

The scope of our project is to assist users in determining their locations indoors, providing them with a better experience. This facilitates time and energy savings, comfortable navigation in spaces, and exploration of new places. Our project offers an innovative and creative solution in the field of indoor navigation.

**1.3. Glossary**
| TERM | DEFINATION|
|---|---|
| Deep Learning | A learning method based on neural networks with the ability to recognize and learn complex patterns.  |
| Similarity Threshold | The value determining the similarity ratio between the user's photo and reference photos. |
| Indoor Map | A symbolic map illustrating the layout of an indoor space. |
| Photo Analysis  |  The process of extracting and classifying features from photos using image processing techniques. |


### 2. OVERALL DESCRIPTION 

**2.1. Product Perspective**
 
• The project includes a mobile application that analyzes photos taken by users using a deep-learning model to determine their locations. 

• The application visually represents users' locations on an indoor map. 

• Key features of the application include photo capture, upload, and result viewing. 

• The application communicates with the server, sending photos to the deep learning model and receiving results. 

• The server stores photos in a database for training new models. 

• The application communicates with the server over an internet connection and requests camera permission from the user.

**2.1.1. Development Methodology**

The Agile development methodology will be employed, ensuring the project is continually updatable and can be developed based on user feedback. The project stages will be planned and implemented in regular sprints. Each sprint includes delivering a software piece that meets the specified requirements. Each sprint comprises requirement analysis, design, coding, testing, and evaluation phases. After each sprint, the software's functionality, quality, and usability are assessed, and necessary improvements are made. At the project's conclusion, a software product that meets all requirements and ensures user satisfaction will be delivered.

**2.2. User Features**

The target audience for our project is the general user base requiring indoor location determination. Users can identify their indoor locations through photos taken using the application. Users must possess the following features to use the application

• Have a mobile device with the Android operating system.

• Have an internet connection.

• Register and log in to the application.

• Grant camera permission to the application.




 

* * * 
## 3.Specific Requirements 
 
### 3.1. Interface Requirements 
 
#### 3.1.1. User Interface 

  The user interface will be worked on Android Mobile devices.

#### 3.1.2 Hardware Interface 

  Minimum System Requirements:
  - CPU: 4 cores or more (1Ghz)
  - GPU: -
  - Memory: 2GB Ram
  - Storage: 1GB Available Space
  - Camera: 2 Megapixel
  - 1 Mb/s internet connection
  - Operating System: Android 7 (Nougat)

#### 3.1.3 Software Interface 

  There are no external software interface requirements.

#### 3.1.4 Communication Interface 

  A stable internet connection is needed.

### 3.2 Detailed Description of Functional Requirements 

**3.2.1 Access to the Internet and Permissions**

* Requirement: An internet connection is necessary for the application to function.

 Description: For the application to run and communicate with the server, users must have a stable internet connection.
* Requirement: The application must ask permission to use the camera.

 Description: To take photos with the device's camera, users need to allow the application to access the camera.

**3.2.2 System Requirements**

* Requirement: The application must function on smartphones running Android 7 (Nougat) or later.

 Description: The minimal system prerequisites guarantee peak efficiency on compatible Android iterations.

* Requirement: The device must have a 2 Megapixel or higher camera.

 Description: For better results, the system needs more resolution.

* Requirement: The device has at least a 4-core processor unit, 2 GB RAM and 1 GB available space or more.

 Description: For the application run smoothly.

**3.2.3 Database Management**

* Requirement: A database on the server must hold uploaded pictures.

 Description: Images are kept to ensure that the accuracy of the application keeps getting better and to train models in the future.

**3.2.4 Photo Analysis**

* Requirement: The server must receive the uploaded photo

 Description: The application communicates with the server to analyze the photo and upload it.

* Requirement: The server must resize the photo for effective processing.

 Description: The dimensions of the photo are optimized for fast internet transmission and accurate deep learning analysis.

* Requirement: The server must perform deep learning analysis on the photo.

 Description: The deep learning model determines the user's location by comparing the uploaded photo against pre-trained models.

* Requirement: The application must display the user's location.

 Description: If the similarity threshold is met, the application displays an indoor map containing the user's location.


 

### 3.3 Non-Functional Requirements 

**3.3.1 Performance**

Requirement: The application must perform deep learning analysis within a reasonable time frame

Rationale: Quick analysis enhances user experience and responsiveness.

**3.3.2 Usability**

Requirement: The user interface must be intuitive and user-friendly.

Rationale: A user-friendly interface ensures ease of use and wider acceptance among the target audience.

**3.3.3 Security**



Requirement: User data, including photos and personal information, must be securely stored and transmitted.

Rationale: Ensuring data security is paramount for user trust and compliance with privacy standards.

**3.3.4 Compatibility**

Requirement: The application must be compatible with Android devices running version 7 (Nougat) or later.

Rationale: Compatibility ensures a broader user base and extends the application's lifespan.

## Use Case
<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/127906663/51656dc6-8e6a-49f4-8b12-7ff89188ddd8" data-canonical-src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/127906663/51656dc6-8e6a-49f4-8b12-7ff89188ddd8" width="750" height="618" /><br>

| Use Case Number   | UC-1 |
|-------------------|-----------|
| Use Case Name     | Mobile Application |
| Actor             | • Primary Actor: User <br/>• Secondary Actor: Mobile Application, Server |
| Description       |  The system uses a mobile application to capture and upload a photo of the user’s surroundings to a server. The server processes the image, identifies the location, and sends back the location information as text and a map to the mobile application. |
| Precondition      |   • The user has installed the mobile application. <br/>• The user is indoors and wants to find their location with the application. |
| Scenario          | 1. The user opens the mobile application. <br/> 2. The user clicks the “Take Photo” button to take a photo of their surroundings. <br/> 3. The photo is uploaded to the server for processing. <br/> 4. The server processes the photo and determines the location. <br/> 5. The server sends back the location information to the mobile application, both as text and on a map. |
| Postcondition     | User receives accurate indoor location or appropriate notification message that guiding next steps. |
| Exceptions        | **A. Internet Connection Loss** <br/>&nbsp;&nbsp; 1. If the internet is lost after the photo is taken, save the photo locally.<br/>&nbsp;&nbsp; 2. Inform the user about the loss of internet connection.<br/>&nbsp;&nbsp; 3. Retry the upload when the internet connection is restored.<br/> **B. Photo Mismatch**<br/>&nbsp;&nbsp; 1. If no match is found, send the user a “Location not found” notification.<br/>&nbsp;&nbsp; 2. Suggest retaking the photo or choosing a different angle for better matching results.<br/> **C. Multiple Matches**<br/>&nbsp;&nbsp; 1. If multiple matches are found, display all possible locations on the map.<!--<br/>&nbsp;&nbsp; <!-- 2. Allow the user to visually select the correct match from the options displayed on the map. --> |
| Related Use Cases | - |

<br><br>

<img src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/127906663/a0472329-9b65-478f-b26b-89dce7e218d7" data-canonical-src="https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/127906663/a0472329-9b65-478f-b26b-89dce7e218d7" width="750" height="618" />

<br/><br/>

| Use Case Number   | UC-2 |
|-------------------|-----------|
| Use Case Name     | Photo Optimization |
| Actor             | Admin, Server |
| Description       | Optimizing photos using a Python algorithm on the server. |
| Precondition      | The admin must have uploaded the raw photos to the server. |
| Scenario          | 1. The admin uploads the raw photos to the server.<br/> 2. The server receives the photos and starts the optimization process.<br/> 3. A Python script is run using libraries like PIL or OpenCV. This script resizes and equalizes the photos, enhances their quality, and reduces their size.<br/> 4. The optimized photos are saved in a designated folder on the server and are ready for further processing.  |
| Postcondition     | The optimized photos have been saved in a designated folder on the server for further processing. |
| Exceptions        | - |
| Related Use Cases | - |

<br/><br/>

| Use Case Number   | UC-3 |
|-------------------|-----------|
| Use Case Name     | Model Training with Optimized Photos |
| Actor             |  Admin, Server |
| Description       | Training a machine learning model on the server using optimized photos. |
| Precondition      | The admin must initiate the training process through a command or interface. |
| Scenario          | 1. The admin initiates the training process through a command or interface.<br/> 2. The server accesses the optimized photos from the designated folder.<br/> 3. A Python script is run using machine learning libraries like TensorFlow or PyTorch. This script trains a model using these optimized photos as input data.<br/> 4. The model learns and adapts according to the provided dataset and parameters set by the admin.<br/> 5. When the training is completed, the results (accuracy, loss metrics, etc.) are given as output for evaluation by the admin. Postconditions: Upon completion of the training, the results (accuracy, loss metrics, etc.) have been given as output for evaluation by the admin. |
| Postcondition     | - |
| Exceptions        | - |
| Related Use Cases | UC-2 |
