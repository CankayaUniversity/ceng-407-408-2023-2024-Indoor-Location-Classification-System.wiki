# Introduction
# Abstract
##  Introduction to Indoor Location
##       Image Processing
##       Python Libraries 
##       Methods of Photo Tagging
Photo tagging is a crucial tool for organizing and managing digital images. This process involves adding meaningful tags to each photo, defining their contents and features.
### 1.Using File Name
    Tagging photos using the file name is one of the simplest and most common methods. Each photo’s file name can create a unique identity reflecting the 
    photo’s content, date, or other specific information. This method requires meaningful and consistent organization of file names. For example, a 
    photo’s file name could be “2023-CANKAYA UNIVERSITY.jpg”. This file name provides information about the date and location where the photo was taken.
### 2.Using a Database
###   2.1 Usage
      The process of using a database to store and associate photo data begins by assigning a unique identity (ID) to each photo. These identities 
      are stored in the database table and associated with other metadata for each photo.
###   2.2 Types of Databases and Details
       * 1. SQLite 
          - Usage Purposes: A lightweight and local database suitable for small projects.
          - Libraries and Tools: The “sqlite3” library can be 
            used to use the SQLite database in Python. 
          - Image Processing Project: An example of an image processing project implemented with SQLite is adding a file or an image to an SQLite table 
            using the SQLite BLOB data type in Python and retrieving this data.
          -[LİNK](https://www.geeksforgeeks.org/how-to-insert-image-in-sqlite-using-python/)
       * 2. MySQL 
          - Usage Purposes: A relational database that meets larger data storage needs. 
          - Libraries and Tools: “MySQL Connector” can be used to use the MySQL database in Python. 
          - Image Processing Project: There is no specific image processing project implemented with MySQL. However, 
            in general, MySQL is used to manage and analyze large data sets, which can be used in image processing applications.
       * 3. PostgreSQL 
          - Usage Purposes: A scalable and extremely powerful relational database. 
          - Libraries and Tools: The “psycopg2” library can be used to use the PostgreSQL database in Python. 
          - Image Processing Project: A project called “PostPic” allows image processing within the PostgreSQL database. This adds a new ‘image’ type to 
            SQL and adds a series of functions to process images and extract features.
          -[LİNK](https://github.com/drotiro/postpic)
### 3.Using a Spreadsheet
    Using an electronic spreadsheet to create a simple relationship is suitable for small-scale projects. Each row contains a photo and associated 
    location information. Related columns can contain information such as file name, location name, latitude, and longitude. 
### Conclusion
    In this project, the PostgreSQL database was chosen to effectively implement photo tagging methods and determine the locations where users take 
    photos. The reasons for choosing PostgreSQL include its ability to respond to the project’s requirements and scalability needs, and the relational 
    database structure’s ability to meet the project’s data management requirements. This choice allows for effective storage, querying, and updating of 
    a large data set, thus facilitating accurate indoor location tagging. Thanks to the scalable structure of PostgreSQL, it can maintain performance as 
    the project grows and more photos are added. This ensures the long-term sustainability of the project.

##       Algorithms
##       Apply Machine Learning to Mobile
     
 Indoor Location Project is an artificial intelligence application that does not predict location by image analysis and will run on mobile.  However, training machine learning models for mobile applications can be challenging due to limitations of device resources, data availability and user privacy. In this literature review you will learn about some of the most effective ways to train machine learning models for mobile applications, such as using cloud services, fused learning, on-device learning and transfer learning.

Training in the Cloud includes two main options: General Purpose Cloud Computing and Hosted Machine Learning.

**General Purpose Cloud Computing:**

General Purpose Cloud Computing is the process of renting one or more computers in someone else's data centre. What you do on these rented computers is entirely up to you. To train your model, you allow these cloud computers to access your training data and you can run your preferred training software on them. When you complete the training, you download the parameters that the model has learnt and delete the process instance. This method ensures that you only pay for the processing time used to train the model. As a result, you can access a trained model anywhere you want.

**Advantages of General Purpose Cloud Computing:**

* Superior flexibility and no liability: When you need more processing power, renting additional computing instances is a more cost-effective option than buying new computers.
* Training is usually done once: If you want to retrain your model, you can rent computers again for a few hours or a few days.
* You are not limited to a specific type of model: You can train various types of models using the training package of your choice.
* You can download and use the trained model.

**Disadvantages of General Purpose Cloud Computing:**

* Knowledge requirement: Training the model is entirely your responsibility. If you do not have sufficient knowledge of machine learning, you may need to hire an expert.
* Uploading training data: Since you will have to upload your training data to the cloud service, you will have to pay not only for processing times but also for storage.

**Hosted Machine Learning:**

One way to train machine learning models for mobile applications is to use cloud services such as Google Cloud AI Platform, Amazon SageMaker or Microsoft Azure Machine Learning. These cloud services offer scalable and flexible computing resources, data storage, and machine learning tools that can handle complex and large-scale training tasks.
You can upload your data to these services, select a pre-built or custom machine learning model, configure training parameters, and monitor the progress and performance of your model. Once your model is trained, you can deploy it to your mobile application through APIs or SDKs.

**Advantages of Hosted Machine Learning:**

* Just upload the data and don't worry about training. 
* You can easily integrate services into your application. You can't do offline inference, but it's easy to get the web service side up and running.

**Disadvantages of Hosted Machine Learning:**

* You need to use these services to perform inference, which can limit offline use on the mobile device itself.
* Limited model options: Services like Amazon Machine Learning may only support certain types of models, which can limit flexibility.
* Broad ecosystem requirement: Large companies have a variety of cloud services and ecosystems, so you may also need access to additional services and storage services.

**Federated Learning:**

Another way to train machine learning models for mobile applications is to use unified learning, a distributed and collaborative approach that allows multiple devices to participate in the training process without sharing their data. Unified learning works by sending a global model to each device, which is updated locally using the device's data. The local updates are then aggregated and applied to the global model in a secure and privacy-preserving manner. Unified learning can reduce the need for centralised data collection, improve the quality and diversity of data, and enable personalised and adaptive models.

**Advantages :**

* Data security: Keeping the training data set on devices, so that a data repository for the model is not needed.
* Data diversity: Challenges other than data security, such as network unavailability on edge devices, can prevent companies from combining datasets from different sources. Unified learning facilitates access to heterogeneous data, even when data sources can only communicate at certain times
* Real-time continuous learning: Models are continuously improved using customer data without the need to collect data for continuous learning.
* Hardware efficiency: This approach uses less complex hardware because unified learning models do not need a complex central server to analyse data.

**Disadvantages:**

* Investment requirements: Coupled learning models may require frequent communication between nodes. This means that storage capacity and high bandwidth are among the system requirements.
* Data privacy: In unified learning, data is not collected on a single entity/server, but multiple devices are available to collect and analyse the data. This can increase the attack surface
* Although only models and not raw data are transmitted to the central server, it is possible to reverse engineer the models to identify customer data. * * Privacy-enhancing technologies such as differential privacy, secure multiparty computing and homomorphic encryption can be used to increase the data privacy capabilities of machine learning.
* Data heterogeneity: In ensemble learning, models from different devices are combined to build a better model. Device specific features may limit the generalisation of models from some devices and reduce the accuracy of the next version of the model.
* Indirect information leakage : The researchers considered situations where one of the federation members could maliciously attack the others by inserting hidden backdoors into the joint global model.
* Joint learning is a relatively new machine learning procedure. Further studies and research are needed to improve its performance.
* Centralisation : There is still a degree of centralisation in machine learning, where a central model uses the output of other devices to build a new model. Researchers propose to use blockchain unified learning (BlockFL) and other approaches to build unified learning models based on zero trust.

**On-Device Learning:**

The third way to train machine learning models for mobile applications is to use on-device learning, a technique that allows devices to train their own models using their own data and resources. On-device learning can provide users with more privacy and control, as well as faster and more responsive models. However, on-device learning may also be limited by the device's battery, memory, processing power and connectivity. On-device learning therefore requires optimising model size, complexity and efficiency, as well as using techniques such as pruning, quantisation and compression. 

**Advantages:**

* Low Latency: On-device ML does not have to wait for the return path to the server and the results to come back. This allows you to get fast results.
* Hardware Acceleration: On-device hardware accelerators (e.g. GPU or TPU) can be used, which helps to achieve faster results.
* Privacy: As user data is processed on the device, it is possible to apply machine learning to sensitive data and the data does not leave the device. This increases privacy.
* Works Offline: On-device ML models allow you to build ML features that do not rely on network connectivity. You can also use users' mobile data plan less because all data is processed on the device.
* Free (No Cost): Instead of maintaining additional servers or paying for cloud computing cycles, you can leverage the processing power of the device.

**Disadvantages:**

* Model Size: On-device ML models must generally be smaller due to the limited storage, memory, computational resources, and power consumption limitations of the appliance. This means that models are generally less powerful.
* Use Case Scenario: The usefulness of on-device models depends on your use case. More complex and larger models may be less powerful than server-based approaches.

**Transfer Learning:**

The fourth way to train machine learning models for mobile applications is to use transfer learning, a method that leverages the knowledge and parameters of a previously trained model for a new task or domain. Transfer learning can save time and resources as well as improve the performance and generalisation of the Amodel. For example, you can use a pre-trained model for image classification, such as ResNet or MobileNet, and fine-tune it for your specific mobile application task, such as face recognition or object detection. Transfer learning can also be combined with other methods such as cloud services, conjoint learning or on-device learning to further enhance model training.

**Advantages:**

* Improving Performance: Transfer learning can lead to better performance on the target task, especially if you have limited data for that task. It uses the knowledge gained from the source task, this source task may have more data.
* Fast Training: Transfer learning can require less time and computational resources than training a model from scratch. This can be especially valuable when resources are limited.
* Reducing Data Requirements: Because the model learns general properties and representations from the source task, it allows you to work with smaller datasets.
* Domain Adaptation: Transfer learning is useful for adapting a model from one domain to another. For example, you can adapt a model trained in one language to work in another language.
* Knowledge Generalisation: The knowledge gained during source task training can be applied to a variety of related target tasks, allowing models to become more versatile.

**Disadvantages:**

* Overfitting: If not carefully tuned, the model may overfit the source task and lead to poor performance on the target task. Tuning and adjustment are important to avoid this problem.
* Loss of Task Specific Information: Transferred knowledge may not capture subtle task-specific nuances and some information may be lost during transfer, especially if the source task is significantly different from the target task.
* Lack of Understanding: Transfer learning can significantly improve performance, but it does not improve understanding of the underlying problem, because the model's decisions are based on learnt patterns and not explicit rules.

##       Train - Testing Research  Phases
##       Conclusion of Literature Review