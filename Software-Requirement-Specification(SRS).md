### 1. Introduction  


1.1. Purpose 

This document details a mobile application project aiming to determine users' locations through photos taken indoors. The project's goal is to enable users to easily find their whereabouts in large indoor spaces, such as shopping malls, hospitals, or schools, without getting lost or asking for directions. The purpose of this document is to define the project's requirements, constraints, and proposed software functionality. It outlines the necessary steps and processes for the successful completion of the project, assisting all stakeholders – developers, test engineers, project managers, and end-users – in understanding the project's goals and expectations. The document serves as a reference throughout the project's stages, facilitating continuous monitoring and corrections when needed. Additionally, it establishes a foundation for future maintenance and updates.

1.2. Scope 

Our project is a mobile application that aims to determine users' locations through photos taken indoors. The application offers users the following functions and features:

•	After downloading the application, users can take a photo at their current location and upload it to the application. The application sends the photo to the server, which compares it with pre-trained deep-learning models. If the photo shows 80% or more similarity with existing models, the server locates the user on the indoor map and returns the information to the application. The application shows the user's location and nearby points of interest, providing an alternative to inadequate floor plans and offering users a quick and efficient solution.

•	Users can contribute to improving the application in areas where it is not yet operational by taking and uploading photos. This community-supported feature enhances the application's coverage.

•	The application analyzes photos taken by users, fixing the photo size at 512x512 pixels. This size ensures both fast internet transmission and sufficient detail. The deep learning stage is performed on the server for performance reasons, enabling users to obtain quick and accurate results. The server stores the photos in the database and uses them to train new models, ensuring the application remains up-to-date and adaptable to new locations.
The limitations, assumptions, and dependencies of our project are as follows:

•	The project will only be developed for mobile devices with the Android operating system. iOS or other operating systems will not be supported.

•	The project will exclusively operate indoors. Results may not be accurate in outdoor or poorly lit environments.

•	The project requires users to have an internet connection; otherwise, the application will not function.

•	Users must grant camera permission for the application to work.

•	User registration and login are mandatory for using the application.

The scope of our project is to assist users in determining their locations indoors, providing them with a better experience. This facilitates time and energy savings, comfortable navigation in spaces, and exploration of new places. Our project offers an innovative and creative solution in the field of indoor navigation.

1.3. Glossary

•	Deep Learning: A learning method based on neural networks with the ability to recognize and learn complex patterns.

•	Similarity Threshold: The value determining the similarity ratio between the user's photo and reference photos.

•	Indoor Map: A symbolic map illustrating the layout of an indoor space.

•	Photo Analysis: The process of extracting and classifying features from photos using image processing techniques.


### 2. General Description 

2.1. Product Perspective
 
The project includes a mobile application that analyzes photos taken by users using a deep-learning model to determine their locations. The application visually represents users' locations on an indoor map. Key features of the application include photo capture, upload, and result viewing. The application communicates with the server, sending photos to the deep learning model and receiving results. The server stores photos in a database for training new models. The application communicates with the server through an internet connection, requiring user location information, camera permission, and registration.

2.1.1. Development Methodology

The Agile development methodology will be employed, ensuring the project is continually updatable and can be developed based on user feedback. The project stages will be planned and implemented in regular sprints. Each sprint includes delivering a software piece that meets the specified requirements. Each sprint comprises requirement analysis, design, coding, testing, and evaluation phases. After each sprint, the software's functionality, quality, and usability are assessed, and necessary improvements are made. At the project's conclusion, a software product that meets all requirements and ensures user satisfaction will be delivered.

2.2. User Features 

The target audience for our project is the general user base requiring indoor location determination. Users can identify their indoor locations through photos taken using the application. Users must possess the following features to use the application

•	Have a mobile device with the Android operating system.

•	Have an internet connection.

•	Register and log in to the application.

•	Grant camera permission to the application.




 

***

### 3.Specific Requirements 
 
3.1. Interface Requirements 
 
3.1.1. User Interface 
 
3.1.2. Hardware Interface 
 
3.1.3.Software Interface 

3.1.4. Communication Interface 
 

3.2 Detailed Description of Functional Requirements 
 
3.2.1 Template for Describing Functional Requirements 
 




3.3 Non-Functional Requirements 
