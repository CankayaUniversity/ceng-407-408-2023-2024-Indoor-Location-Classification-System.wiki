# Introduction
# Abstract
##  Introduction to Indoor Location
##       Image Processing
***
##       Python Libraries 
### 1. Introduction to Python Libraries
Python includes many libraries that can facilitate our work. These libraries can assist in areas such as image processing, machine learning, deep learning, and many more.

1. **_OpenCV_**, is an open-source library for image processing and computer vision.
2. **_Scikit-learn_**, includes many machine learning algorithms such as classification, regression, clustering, and dimension reduction.
3. **_TensorFlow_**, is used to build deep learning models and is ideal for applications such as object detection, face recognition, and natural language processing.
4. **_Keras_**, is an open-source artificial neural network library and can be used in conjunction with other machine learning libraries like TensorFlow, Theano.
5. **_PyTorch_**, is an open-source machine learning library developed by Facebook and is used to build deep learning models similar to TensorFlow.
6. **_Chainer_**, is used to build deep learning models.
7. **_Hyperlearn_**, is a machine learning library optimized for working with large datasets.
8. **_Pillow_**, is used for image processing.
9. **_Scikit-image_**, is used for image processing.
10. **_Sci-py_**, is used for scientific and technical calculations.
11. **_Mahotas_**, is used for image processing and computer vision.
12. **_SimpleITK_**, is used for medical(mostly) image processing, analysis and overlapping images.
13. **_pgmagick_**, is used for image processing.
14. **_Caffe_**, is used to build deep learning models.
15. **_wxPython_**, is used to create graphical user interfaces.
16. **_PyQt_**, is used to create graphical user interfaces.

> Mobile app libraries will be added. (Kİvy, BeeWare, Django)

### 2. Sample Functions

1. OpenCV: The `cv2.imread()` function is used to read an image. The `cv2.cvtColor()` function is used to change the color space of an image. The `cv2.matchTemplate()` function is used to search for a template in an image. The `cv2.Canny()` function is used to detect edges in an image.
2. Scikit-learn: The `train_test_split()` function is used to split the data into training and test sets. The `KMeans()` function is used for clustering.
3. TensorFlow: The `tf.keras.models.Sequential()` function is used to create a sequential model. The `tf.keras.layers.Dense()` function is used to add a fully connected layer.
4. Keras: The `keras.models.Sequential()` function is used to create a sequential model. The `keras.layers.Dense()` function is used to add a fully connected layer. The `keras.preprocessing.image.ImageDataGenerator()` class is used for image data augmentation. The `keras.callbacks.ModelCheckpoint()` class is used to save model weights during training.
5. PyTorch: The `torch.nn.Module` class is used to create a customized deep learning model. The `torch.nn.Linear()` function is used to add a fully connected layer. The `torch.utils.data.DataLoader()` class is used for data loading and preprocessing. The `torch.optim.SGD()` class is used to implement the stochastic gradient descent optimization algorithm.
6. Chainer: The `chainer.datasets.get_mnist()` function is used to download the MNIST dataset. The `chainer.training.Trainer()` class is used to create a training loop. The `chainer.optimizers.Adam()` class is used to implement the Adam optimization algorithm. The `chainer.datasets.get_cifar10()` function is used to download the CIFAR-10 dataset.
7. Hyperlearn: The `hyperlearn.FastSVM()` class is used to create a fast support vector machine model. The `hyperlearn.FastPCA()` class is used to create a fast PCA (Principal Component Analysis) model. The `hyperlearn.FastTSNE()` class is used to create a fast t-SNE (t-Distributed Stochastic Neighbor Embedding) model.
8. Pillow: The `Image.open()` function is used to read an image. The `Image.resize()` function is used to change the size of an image. The `Image.rotate()` function is used to rotate an image.
9. Scikit-image: The `skimage.io.imread()` function is used to read an image. The `skimage.filters.sobel()` function is used to detect edges in an image. The `skimage.color.rgb2gray()` function is used to convert an image to grayscale.
10. Sci-py: The `scipy.optimize.minimize()` function is used to minimize a function. The `scipy.integrate.quad()` function is used to calculate the integral of a function over a certain range. The `scipy.stats.norm()` class provides normal distribution functions.
11. Mahotas: The `mahotas.morph.hitmiss()` function is used to detect a specific structure in an image. The `mahotas.segmentation.watershed()` function is used to segment an image. The `mahotas.features.haralick()` function is used to calculate the Haralick texture features of an image. The `mahotas.thresholding.otsu()` function is used to calculate the Otsu threshold for an image.
12. SimpleITK: The `sitk.ReadImage()` function is used to read an image. The `sitk.SmoothingRecursiveGaussianImageFilter()` class is used to smooth an image. The `sitk.CastImageFilter()` class is used to change the data type of an image.
13. pgmagick: The `pgmagick.Image().scale()` function is used to scale the size of an image. The `pgmagick.Geometry()` class is used to specify the size and position of an image. The `pgmagick.Draw()` class is used to draw on an image. The `pgmagick.Color()` class is used to create a color.
14. Caffe: The `caffe.Net()` function is used to create a deep learning model. The `caffe.Solver()` class is used to train a deep learning model. The `caffe.io.load_image()` function is used to read an image.
15. wxPython: The `wx.App()` function is used to create an application. The `wx.Frame()` class is used to create a window. The `wx.Panel()` class is used to create a panel within a window. The `wx.Menu()` class is used to create a menu. The `wx.MessageBox()` function is used to display a message box. The `wx.TextCtrl()` class is used to create a text input box. The `wx.CheckBox()` class is used to create a checkbox.
16. PyQt: The `QApplication()` function is used to create an application. The `QMainWindow()` class is used to create a main window. The `QPushButton()` class is used to create a button. The `QLabel()` class is used to create a label. The `QLineEdit()` class is used to create a text input field. The `QComboBox()` class is used to create a dropdown list box. The `QSlider()` class is used to create a slider.

> Mobile app libraries will be added. (Kİvy, BeeWare, Django)

### 3. Some Function Applications
### 3.1 OpenCV
[OpenCV Template Matching](https://docs.opencv.org/3.4/d4/dc6/tutorial_py_template_matching.html)

A cropped image from the full image:

![messi_face](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/123945363/b89cab7c-ac5f-4b39-aee1-b07d0d25f7c1)


Result of Algorithm:

![image](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/123945363/f11480e3-7525-4009-b172-efdffc11eed7)

Another Algorithm's Result For Mario's Coins:

![res_mario](https://github.com/CankayaUniversity/ceng-407-408-2023-2024-Indoor-Location-Classification-System/assets/123945363/4f2e64ca-bb0d-45f2-a895-0e9f397f0e08)



***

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
Many algorithms can be used for indoor scene recognition, but deep learning models work particularly well. several methods and algorithms:
   * **Convolutional Neural Networks (CNNs):** CNNs are frequently utilized for scene recognition tasks, particularly for pre-trained models such as VGG, ResNet, or Inception. You can use the knowledge you've gained from working with massive datasets like ImageNet with transfer learning.
   * **Recurrent Neural Networks (RNNs):** RNNs are useful for capturing dependencies over time in sequential data in indoor scenes. Networks with Long Short-Term Memory (LSTM) are a popular option.
   * **Capsule Networks:** Dynamic Routing Between Capsules (CapsNet) is one example of a capsule network that is intended to better capture hierarchical relationships in the data and may prove helpful in the recognition of intricate indoor scenes.
   * **Autoencoders:** Autoencoders can be used for unsupervised learning to acquire practical indoor scene representations. One kind of autoencoder that gives the model a probabilistic component is called a variational autoencoder (VAE).
   * **Spatial Pyramid Matching (SPM):** This technique enables the model to identify patterns at various scales by capturing spatial hierarchies in an image. This has potential applications in indoor scene recognition.
   * **Bag of Visual Words (BoVW):** The Bag of Visual Words (BoVW) is a conventional technique that uses a histogram of visual words to represent an image. For scene recognition, it can be used in conjunction with SVMs and other machine learning classifiers.
   * **Gated Recurrent Units (GRUs):** GRUs are a recurrent neural network type that is similar to LSTMs and can be useful for indoor scene recognition, particularly in situations where there is a lack of training data.
   * **Attention Mechanisms:** By including attention mechanisms in your model, you can help it focus on particular areas of an image, which is useful when identifying significant details in indoor scenes.
   * **Ensemble Learning:** Merge several models to achieve better results. The predictions of several models can be combined using ensemble techniques like bagging or boosting.
   * **3D Convolutional Networks:** 3D convolutional networks can be useful for capturing spatiotemporal features in indoor scenes if your data contains depth information or image sequences (such as video).

_When selecting an algorithm, take the size of your dataset, the intricacy of the scenes, and the available computational resources into account. Improved performance may result from trying various strategies and honing the selected model on your particular dataset._

**Convolutional Neural Networks (CNNs):** One type of deep learning model called Convolutional Neural Networks (CNNs) is intended to process structured grid data, like images. They showed exceptional efficacy in a range of computer vision tasks, such as object detection, scene recognition, and image classification.

_The following are some essential characteristics and concepts of CNNs:_

* **Pooling Layers:** The learned features become more translation- and scale-invariant when the pooling layers downsample the input volume's spatial dimensions, which lowers the network's processing load.

* **Activation Functions:** Rectified Linear Unit (ReLU), a popular activation function in CNNs, adds non-linearity to the model and aids in the network's ability to recognize intricate patterns.

* **Fully Connected Layers:** Fully connected layers are often used towards the end of a CNN to make predictions based on the learned features. These layers connect every neuron to every neuron in the previous and subsequent layers, allowing the network to make complex, high-level predictions.

* **Striding:** Convolutional striding involves skipping some pixels as the filter is slid across the input. This can help to reduce the output volume's spatial dimensions.

* **Padding:** Padding involves adding extra pixels around the input image, which can be useful to preserve spatial information and prevent information loss at the edges.

* **Transfer Learning:** CNNs are frequently used in transfer learning, which involves fine-tuning a pre-trained model on a large dataset (e.g., ImageNet) on a specific task with a smaller dataset. This assists in optimizing the value of the knowledge gained from the larger dataset.

* **Dropout:** Dropout is a regularization technique where randomly selected neurons are ignored during training. This helps prevent overfitting and improves the generalization of the model.

* **Batch Normalization:** Batch normalization normalizes a layer's input by adjusting and scaling the activations. It aids in the stabilization and acceleration of the training process.

* **Data Augmentation:** Data augmentation involves applying random transformations (such as rotation, scaling, or flipping) to the training data to increase its diversity. This helps improve the model's ability to generalize to unseen data.

* **Hyperparameter Tuning:** CNNs have various hyperparameters, such as learning rate, batch size, and the number of layers. Experimenting with these hyperparameters can significantly impact the performance of the model.

* **Loss Functions:** The choice of a loss function depends on the task (e.g., categorical crossentropy for classification). It quantifies how well the model is performing and is used during the training process to adjust the model's parameters.

_CNNs have been essential in advancing the field of computer vision and are used in a variety of applications ranging from image recognition to medical image analysis._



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

#       Train - Testing Research  Phases
## 1.	Data Collection and Preparation 
   Data preparation and collection play a fundamental role in the classification of interior parts, and it is important to study the available information in the literature and employ good practices. Many studies highlight the importance of a good dataset in improving the performance of machine learning algorithms. A rigorous data collection process not only collects a variety of indoor images, but also ensures that each image is accurately tagged with location information. This careful labeling provides the ground truth necessary to effectively train machine learning models. In the context of data preparation, it is important to address challenges such as data cleansing, ensuring labeling consistency, and managing imbalances in the dataset. Existing literature provides information on effective preprocessing techniques such as image normalization and boosting, which increases the robustness of the dataset and improves the generalization capabilities of machine learning models.
### 1.1	Data Cleansing
   The data cleaning process aims to correct or eliminate errors, omissions, and anomalies in the collected data set. This stage is vital to ensure accurate learning of the model and the reliability of the results by increasing its generalization ability. There are various approaches to developing and optimizing data cleaning strategies. These approaches include different methodologies such as statistical methods, machine learning-based techniques, and manual inspection. An important issue to consider during the data cleaning process is that the cleaning processes do not negatively affect the learning capacity of the model and do not cause loss of accuracy.
### 1.2	Data Standardization and Scaling
Data standardization and scaling play a significant role in machine learning and statistical analysis projects because these methods ensure that different features in datasets are comparable and consistent with each other. Standardization ensures accurate results during the training process of the model by aligning measurement units and distributions with the same unit and scale. Scaling helps optimize the model by compressing or transforming feature values into a certain range. These methods increase the generalization ability of the model, reducing the risk of overfitting and ensuring consistency in feature engineering processes, so projects achieve more reliable and robust results.
### 1.3	Data Splitting
It is a critical strategy that manages the training, validation, and testing phases of the model.  It reveals that the successful implementation of this strategy is important in determining the overall performance of the project and its ability to generalize. Using training data in learning the features of the model, validation data in hyperparameter tuning and overfitting control, and testing data in general performance evaluation provides an effective way to increase the success of the project.
## 2.	Model Types and Architecture
The importance of model types in scene recognition projects varies depending on the goals of the project, the amount of available data, computational resources, and the characteristics of the scene recognition problem. Choosing the right model type is a critical decision for the success of the project, and best results are often achieved with a combination of these models. The success of scene recognition projects is considered to depend on selecting the model considering the project's characteristics, adopting a learning strategy suitable for the available data amount, and efficiently utilizing computational resources. Using the model that we obtained the best results from by testing the models on the project will give positive results in terms of the performance of the project. 
### 2.1 Convolutional Neural Networks (CNN)
* Convolutional Neural Network (CNN or convnet) is a subset in the field of machine learning. It is one of several types of artificial neural networks used for different applications and data types. A CNN is a type of network architecture for deep learning algorithms, used primarily in tasks involving image recognition and pixel data processing. 
CNNs can learn visual hierarchy through convolution operations. These features allow for more effective extraction of objects, patterns, and features within the scene.
### 2.2 Residual Networks (ResNet)
* A Residual Neural Network (ResNet for short) is a deep learning model in which weight layers learn residual functions based on layer inputs. Having skip connections, ResNet performs identity mappings and adds these outputs to the layer outputs. ResNet architecture improves the performance of deep neural networks by making them easier to train. This is important to better understand and learn complex scenes.
### 2.3 Recurrent Neural Networks (RNN) and Long Short-Term Memory Networks (LSTM)
* Recurrent Neural Networks (RNN) are a type of neural network used to process time series data and sequential information. RNNs can model dependencies over time by storing information from previous steps in their memory and using it together with current input.
	* Long Short-Term Memory Networks (LSTM) are a type of RNNs developed to increase their ability to model long-term dependencies over time. LSTMs can learn long-term dependencies more effectively, overcoming the problems in RNNs, especially thanks to their long-term memory and ability to store information.
### 2.4 Densely Connected Convolutional Networks (DenseNet)
* DenseNet design is based on a simple and basic principle. DenseNet's architecture consists of transition layers and dense blocks. Each convolution layer in a dense block is connected to every other layer in the block. This is accomplished by connecting the output of each layer to the input of the next layer, creating a shortcut connection. Transition layers allow the network to grow effectively by reducing the size of feature maps between dense blocks.
### 2.5 SIFT (Scale Invariant Feature Transform) and kNN ( K-Nearest Neighbors)
* SIFT is an algorithm used to extract features that are robust to scale change. It finds salient points in the scene and extracts feature vectors specific to these points. These feature vectors are resilient to scale, rotation, and illumination changes. Thanks to these features, the SIFT algorithm can match similar features at different image viewing angles and in various conditions. The SIFT algorithm is often used in feature matching and object recognition applications.
* The kNN algorithm uses most of its nearest neighbors to classify or predict a data point. In the context of scene recognition, it is commonly used to determine the class of a data point using feature vectors of pre-labeled sample images. As a negative feature of kNN algorithm, in large data sets and high-dimensional feature spaces, the computational cost may increase.
## 3.	Epochs, Iteration and Batch
* An **‘’epoch’’** is defined as the total number of iterations of the entire training dataset in a single cycle for machine learning model training, where all training data is used simultaneously.
Another way to express an epoch is the number of cycles a training data set completes around an algorithm. A pass is counted as one when it completes both forward and reverse passes of the data set. The epoch number is considered a hyperparameter and determines how many times the full data set should be processed by the learning algorithm.
* The total number of **‘’batches’’** required to complete an epoch is called **"iteration"**. The batch number is equal to the total number of iterations for an epoch.
* Batch size is a hyperparameter that defines the number of samples to run on a given machine learning model before updating the internal model parameters. A batch can be thought of as a for loop that processes one or more examples and makes predictions. These predictions are then compared to the expected output variables at the end of the batch. By comparing two values, the error is calculated and then used to improve the model.
### 3.1	Differences Between Epoch and Batch Machine Learning
* _**Epoch**_ is the complete passing through of all the datasets exactly at once. 
* The _**batch**_ is the dataset that has been divided into smaller parts to be fed into the algorithm.
* The number of _**epochs**_ can be anything between one and infinity.
* The _**batch**_ size is always equal to or more than one and equal to or less than the number of samples in the training set.

##       Conclusion of Literature Review