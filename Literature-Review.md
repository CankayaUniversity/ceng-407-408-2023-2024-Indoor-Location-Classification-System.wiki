# 1. Introduction
Nowadays, with the widespread use of mobile devices, the integration of advanced technologies into our daily lives has become increasingly important. Among these technologies, image recognition is a notable field that promises innovative solutions to address various challenges. One of these challenges is improving the user experience indoors, where traditional GPS-based location services face their limitations. The goal of this project is to redefine indoor navigation by leveraging the power of image recognition techniques to classify the location of images taken indoors. By combining machine learning techniques, particularly those based on computer vision, it aims to provide users with real-time information about exactly where they are in each building.Unlike outdoors, where GPS signals are not dominant, indoor navigation requires exact details. Interior spaces with complex layouts and diverse functions can pose problems for mainstream geolocation applications. This project aims to provide users with an improved and contextually appropriate indoor positioning system by addressing the inherent limitations of GPS indoors.

# 2. Abstract
In today's context, the paramount significance of integrating widely used mobile devices and advanced technologies into our daily lives is underscored. Among these technologies, one notable area that promises to provide solutions to various challenges is image recognition technology. One of these challenges is improving the user experience indoors, where traditional GPS-based location services are at their limits. This project aims to redefine indoor navigation by leveraging the power of image recognition techniques to classify the location of images taken indoors. By combining machine learning techniques, particularly those based on computer vision, it aims to provide users with real-time information about exactly where they are in each building. Unlike outdoors, where GPS signals don't dominate, indoor navigation requires precise detail. Interior spaces with complex layouts and diverse functions can present challenges for mainstream geolocation applications Therefore, this initiative aims to provide users with an improved and contextually appropriate indoor positioning system by addressing the inherent limitations of GPS indoors.

##      3. Python Libraries 
### 3.1. Introduction to Python Libraries
Python includes many libraries that can facilitate our work. These libraries can assist in areas such as image processing, machine learning, deep learning, and more.

1. **Image Processing and Computer Vision Libraries** : These libraries are used for image processing and computer vision applications. These libraries include `OpenCV`, `Pillow`, `Scikit-image`, `Mahotas`, `SimpleITK`, and `pgmagick`[1].

2. **Machine Learning Libraries** : These libraries are used to create machine learning and deep learning models. These libraries include `Scikit-learn`, `TensorFlow`, `Keras`, `PyTorch`, `Chainer`, `Hyperlearn`, and `Caffe`[2].

3. **Graphical User Interface (GUI) Libraries** : These libraries are used to create graphical user interfaces for desktop applications. These libraries include `wxPython` and `PyQt`[3].

4. **Cross-Platform Mobile Application Development Libraries** : These libraries are used to develop cross-platform mobile applications. These libraries include `Kivy` and `BeeWare`. You can create applications that run on Windows, Linux, macOS, iOS, and Android with these libraries[4].

5. **Web Development Libraries** : These libraries are used to develop web applications. These libraries include `Django`[5].

6. **Scientific Computing Libraries** : These libraries are used for scientific and technical computations. These libraries include `Sci-py`[6].



### 3.2. Sample Functions

1. **OpenCV**: The `cv2.imread()` function is used to read an image. The `cv2.matchTemplate()` function is used to search for a template in an image. The `cv2.Canny()` function is used to detect edges in an image.

2. **Keras**: The `keras.models.Sequential()` function is used to create a sequential model.

3. **PyTorch**: The `torch.nn.Module` class is used to create a customized deep learning model.

4. **Scikit-image**: The `skimage.io.imread()` function is used to read an image. The `skimage.filters.sobel()` function is used to detect edges in an image.

5. **Mahotas**: The `mahotas.morph.hitmiss()` function is used to detect a specific structure in an image. The `mahotas.segmentation.watershed()` function is used to segment an image.

6. **Caffe**: The `caffe.Net()` function is used to create a deep learning model. The `caffe.Solver()` class is used to train a deep learning model. The `caffe.io.load_image()` function is used to read an image.



***

##      4. Methods of Photo Tagging
Photo tagging is a crucial tool for organizing and managing digital images. This process involves adding meaningful tags to each photo, defining their contents and features.
### 4.1. Using File Name
Tagging photos using the file name is one of the simplest and most common methods. Each photo’s file name can create a unique identity reflecting the 
photo’s content, date, or other specific information. This method requires meaningful and consistent organization of file names. For example, a 
photo’s file name could be “ORTAK ALAN 1*.jpg”. This file name provides information about the date and location where the photo was taken[7].
### 4.2. Using a Database
###   4.2.1 Usage
     
 The process of using a database to store and associate photo data begins by assigning a unique identity (ID) to each photo. These identities 
      are stored in the database table and associated with other metadata for each photo.
### 4.2.2 Types of Databases and Details
 1. SQLite 
- Usage Purposes: A lightweight and local database suitable for small projects. 
- Image Processing Project: An example of an image processing project implemented with SQLite is adding a file or an image to an SQLite table using the SQLite BLOB data type in Python and retrieving this data.

 2. MySQL 
- Usage Purposes: A relational database that meets larger data storage needs.  
- Image Processing Project: There is no specific image processing project implemented with MySQL. However, in general, MySQL is used to manage and analyze large data sets, which can be used in image processing applications.
 3. PostgreSQL 
- Usage Purposes: A scalable and extremely powerful relational database.  
- Image Processing Project: A project called “PostPic” allows image processing within the PostgreSQL database. This adds a new ‘image’ type to SQL and adds a series of functions to process images and extract features[8].

### 4.3.Using a Spreadsheet
Using an electronic spreadsheet to create a simple relationship is suitable for small-scale projects. Each row contains a photo and associated location information. Related columns can contain information such as file name, location name, latitude, and longitude[9]. 


***

#     5. Data Collection and Preparation
The fundamental success in machine learning is based on a robust dataset, and in this context, labeling various indoor images with location information is the primary step in creating a rich dataset for model training. Techniques such as image normalization and scaling increase the robustness of the dataset by dealing with its complexities, as well as improving generalization capabilities. Data cleansing aims to correct errors in the collected data set and helps the model continue its learning with accuracy. In addition, it includes various approaches to avoid loss of accuracy. Statistical methods and machine learning techniques are used to optimize these processes and maintain model accuracy. Additionally, data standardization and scaling are important to ensure comparability across features. While standardization helps achieve more accurate results during model training by aligning units and distributions, scaling increases generalization ability and reduces the risk of overlearning by compressing feature values into a certain range. Data splitting strategy, which is another important method is a critical element that effectively manages the training, validation, and testing phases of the model. Training data is used to learn model features, validation data is used for hyperparameter tuning and overlearning control, and test data is used for overall performance evaluation, providing a powerful strategy to increase project success. This comprehensive process plays an important role in increasing the reliability and success level of the machine learning model[10][11].

## 5.1	Model Types and Architecture
The importance of model types in scene recognition projects varies depending on the goals of the project, the amount of available data, computational resources, and the characteristics of the scene recognition problem. Choosing the right model type is a critical decision for the success of the project, and best results are often achieved with a combination of these models. The success of scene recognition projects is considered to depend on selecting the model considering the project's characteristics, adopting a learning strategy suitable for the available data amount, and efficiently utilizing computational resources. Using the model that we obtained the best results from by testing the models on the project will give positive results in terms of the performance of the project. 
### Convolutional Neural Networks (CNN)
 Convolutional Neural Network (CNN or convnet) is a subset in the field of machine learning. It is one of several types of artificial neural networks used for different applications and data types. A CNN is a type of network architecture for deep learning algorithms, used primarily in tasks involving image recognition and pixel data processing. 
CNNs can learn visual hierarchy through convolution operations. These features allow for more effective extraction of objects, patterns, and features within the scene[12].
### Residual Networks (ResNet)
 A Residual Neural Network (ResNet for short) is a deep learning model in which weight layers learn residual functions based on layer inputs. Having skip connections, ResNet performs identity mappings and adds these outputs to the layer outputs. ResNet architecture improves the performance of deep neural networks by making them easier to train. This is important to better understand and learn complex scenes[13].
### Recurrent Neural Networks (RNN) and Long Short-Term Memory Networks (LSTM)
 Recurrent Neural Networks (RNN) are a type of neural network used to process time series data and sequential information. RNNs can model dependencies over time by storing information from previous steps in their memory and using it together with current input.
 Long Short-Term Memory Networks (LSTM) are a type of RNNs developed to increase their ability to model long-term dependencies over time. LSTMs can learn long-term dependencies more effectively, overcoming the problems in RNNs, especially thanks to their long-term memory and ability to store information[14].
### Densely Connected Convolutional Networks (DenseNet)
 DenseNet design is based on a simple and basic principle. DenseNet's architecture consists of transition layers and dense blocks. Each convolution layer in a dense block is connected to every other layer in the block. This is accomplished by connecting the output of each layer to the input of the next layer, creating a shortcut connection. Transition layers allow the network to grow effectively by reducing the size of feature maps between dense blocks[15].
### SIFT (Scale Invariant Feature Transform) and kNN ( K-Nearest Neighbors)
 SIFT is an algorithm used to extract features that are robust to scale change. It finds salient points in the scene and extracts feature vectors specific to these points. These feature vectors are resilient to scale, rotation, and illumination changes. Thanks to these features, the SIFT algorithm can match similar features at different image viewing angles and in various conditions. The SIFT algorithm is often used in feature matching and object recognition applications.
 The kNN algorithm uses most of its nearest neighbors to classify or predict a data point. In the context of scene recognition, it is commonly used to determine the class of a data point using feature vectors of pre-labeled sample images. As a negative feature of kNN algorithm, in large data sets and high-dimensional feature spaces, the computational cost may increase[16][17].

***

##      6. Algorithms
Many algorithms can be used for indoor scene recognition, but deep learning models work particularly well. several methods and algorithms:
   * **Convolutional Neural Networks (CNNs):** CNNs are frequently utilized for scene recognition tasks, particularly for pre-trained models such as VGG, ResNet, or Inception. You can use the knowledge you've gained from working with massive datasets like ImageNet with transfer learning[18]. 
   * **Recurrent Neural Networks (RNNs):** RNNs are useful for capturing dependencies over time in sequential data in indoor scenes. Networks with Long Short-Term Memory (LSTM) are a popular option[19]. 
   * **Capsule Networks:** Dynamic Routing Between Capsules (CapsNet) is one example of a capsule network that is intended to better capture hierarchical relationships in the data and may prove helpful in the recognition of intricate indoor scenes[20].
   * **Autoencoders:** Autoencoders can be used for unsupervised learning to acquire practical indoor scene representations. One kind of autoencoder that gives the model a probabilistic component is called a variational autoencoder (VAE)[21]. 
   * **Spatial Pyramid Matching (SPM):** This technique enables the model to identify patterns at various scales by capturing spatial hierarchies in an image. This has potential applications in indoor scene recognition[22].
   * **Bag of Visual Words (BoVW):** The Bag of Visual Words (BoVW) is a conventional technique that uses a histogram of visual words to represent an image. For scene recognition, it can be used in conjunction with SVMs and other machine learning classifiers[23].
   * **Gated Recurrent Units (GRUs):** GRUs are a recurrent neural network type that is similar to LSTMs and can be useful for indoor scene recognition, particularly in situations where there is a lack of training data[24].
   * **Attention Mechanisms:** By including attention mechanisms in your model, you can help it focus on particular areas of an image, which is useful when identifying significant details in indoor scenes[25].
   * **Ensemble Learning:** Merge several models to achieve better results. The predictions of several models can be combined using ensemble techniques like bagging or boosting[26].
   * **3D Convolutional Networks:** 3D convolutional networks can be useful for capturing spatiotemporal features in indoor scenes if your data contains depth information or image sequences (such as video)[27][28].

When selecting an algorithm, take the size of your dataset, the intricacy of the scenes, and the available computational resources into account. Improved performance may result from trying various strategies and honing the selected model on your particular dataset.

**Convolutional Neural Networks (CNNs):** One type of deep learning model called Convolutional Neural Networks (CNNs) is intended to process structured grid data, like images. They showed exceptional efficacy in a range of computer vision tasks, such as object detection, scene recognition, and image classification[29].

The following are some essential characteristics and concepts of CNNs:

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

CNNs have been essential in advancing the field of computer vision and are used in a variety of applications ranging from image recognition to medical image analysis.


***


##     7.  Apply Machine Learning to Mobile
     
 Indoor Location Project is an artificial intelligence application that does not predict location by image analysis and will run on mobile.  However, training machine learning models for mobile applications can be challenging due to limitations of device resources, data availability and user privacy. In this literature review you will learn about some of the most effective ways to train machine learning models for mobile applications, such as using cloud services, fused learning, on-device learning and transfer learning.

Training in the Cloud includes two main options: General Purpose Cloud Computing and Hosted Machine Learning.

**7.1. General Purpose Cloud Computing:**

General Purpose Cloud Computing is the process of renting one or more computers in someone else's data centre. What you do on these rented computers is entirely up to you. To train your model, you allow these cloud computers to access your training data and you can run your preferred training software on them. When you complete the training, you download the parameters that the model has learnt and delete the process instance. This method ensures that you only pay for the processing time used to train the model. As a result, you can access a trained model anywhere you want[30].

General-purpose cloud computing offers several benefits, including superior flexibility and minimal liability. When additional processing power is needed, renting computing instances proves to be a more cost-effective solution compared to purchasing new computers. Training processes are typically executed once, allowing for the efficient retraining of models by renting computing resources for short durations. Additionally, users are not confined to a specific type of model, enabling the training of various models using the preferred training package. Furthermore, the trained models can be easily downloaded and utilized as needed.

Despite its advantages, general-purpose cloud computing comes with certain drawbacks. One notable challenge is the knowledge requirement for model training, placing the entire responsibility on the user. If individuals lack sufficient expertise in machine learning, they may need to hire an expert to navigate the complexities of the training process. Another disadvantage is the necessity to upload training data to the cloud service, incurring costs not only for processing times but also for storage. This additional expense adds to the overall financial considerations of utilizing general-purpose cloud computing services[31].


**7.2. Hosted Machine Learning:**

One way to train machine learning models for mobile applications is to use cloud services such as Google Cloud AI Platform, Amazon SageMaker or Microsoft Azure Machine Learning. These cloud services offer scalable and flexible computing resources, data storage, and machine learning tools that can handle complex and large-scale training tasks.
You can upload your data to these services, select a pre-built or custom machine learning model, configure training parameters, and monitor the progress and performance of your model. Once your model is trained, you can deploy it to your mobile application through APIs or SDKs.

Hosted machine learning presents several advantages, simplifying the deployment and integration process. Users can upload their data without the need to worry about the intricacies of the training phase. Additionally, seamless integration of services into applications is facilitated, making it easy to establish and operate the web service side. While offline inference may not be feasible, the focus is on quickly setting up and utilizing the web services.

However, hosted machine learning also comes with certain drawbacks. Users are reliant on these services for inference, potentially limiting offline usage on mobile devices. The range of model options may be restricted, especially with services like Amazon Machine Learning that support only specific types of models, reducing overall flexibility. Moreover, a broad ecosystem requirement is imposed, as large companies often integrate various cloud services and ecosystems. This may necessitate access to additional services and storage solutions, adding complexity to the overall implementation[32].


**7.3. On-Device Learning:**

The third way to train machine learning models for mobile applications is to use on-device learning, a technique that allows devices to train their own models using their own data and resources. On-device learning can provide users with more privacy and control, as well as faster and more responsive models. However, on-device learning may also be limited by the device's battery, memory, processing power and connectivity. On-device learning therefore requires optimising model size, complexity and efficiency, as well as using techniques such as pruning, quantisation and compression. 

On-device machine learning offers several key advantages. Firstly, it provides low latency as there is no need to wait for data to travel to and from a server, resulting in fast results. Hardware acceleration, such as the use of GPUs or TPUs, contributes to achieving faster processing speeds. Privacy is enhanced since user data is processed directly on the device, allowing the application of machine learning to sensitive information without transmitting data elsewhere. On-device ML works offline, enabling the development of features that do not depend on network connectivity and reducing reliance on users' mobile data plans. Additionally, it is cost-effective as it utilizes the processing power of the device without the need for additional servers or cloud computing expenses.

However, on-device machine learning has its limitations. One significant drawback is the constraint on model size, dictated by limited storage, memory, computational resources, and power consumption of the device. Consequently, on-device models are generally less powerful compared to larger server-based counterparts. The effectiveness of on-device models also depends on the specific use case, with more complex and extensive models potentially being less powerful than their server-based counterparts[33].


**7.4. Transfer Learning:**

The fourth way to train machine learning models for mobile applications is to use transfer learning, a method that leverages the knowledge and parameters of a previously trained model for a new task or domain. Transfer learning can save time and resources as well as improve the performance and generalisation of the Amodel. For example, you can use a pre-trained model for image classification, such as ResNet or MobileNet, and fine-tune it for your specific mobile application task, such as face recognition or object detection. Transfer learning can also be combined with other methods such as cloud services, conjoint learning or on-device learning to further enhance model training.

Transfer learning offers several advantages in machine learning applications. One notable benefit is the potential for improving performance on a target task, particularly when data for that task is limited. By leveraging knowledge gained from a source task with a potentially larger dataset, transfer learning enhances the model's capabilities. The process is also efficient in terms of training time and computational resources, making it valuable when such resources are constrained. Transfer learning contributes to reducing data requirements as the model learns general properties and representations from the source task, allowing effective work with smaller datasets. Additionally, it facilitates domain adaptation, enabling the adjustment of a model trained in one domain to work effectively in another, such as translating a model from one language to another. The knowledge gained during source task training can be generalized, making models more versatile across related target tasks[34].

Despite its advantages, transfer learning comes with certain drawbacks. One significant concern is the risk of overfitting if the model is not carefully tuned for the target task, potentially leading to poor performance. Tuning and adjustment become crucial to address this issue. Another disadvantage is the potential loss of task-specific information during knowledge transfer, particularly if the source task significantly differs from the target task. This could result in the model not capturing subtle task-specific nuances. Additionally, while transfer learning enhances performance, it does not contribute to a deeper understanding of the underlying problem, as the model's decisions are based on learned patterns rather than explicit rules[35].


***

##     8.  Conclusion of Literature Review
Our research focuses on the indoor navigation challenges encountered with the widespread use of mobile devices and addresses the potential of image recognition and machine learning techniques to provide innovative solutions to these problems. Python libraries offer useful tools for image processing, computer vision, machine learning and mobile application development.  Photo tagging methods emphasize effective organization of digital images using filenames, databases, and spreadsheets, creating a rich dataset for model training. Data collection and preparation processes highlight the importance of a robust dataset as the foundation for success in machine learning. Techniques to support model training ensure the accuracy of the model by dealing with the complexities of the dataset and increasing its generalization capabilities. Various model types, architectures, and image recognition algorithms address different solutions for indoor scene recognition projects. These models include various structures such as Convolutional Neural Networks (CNNs), Residual Networks (ResNets), Recurrent Neural Networks (RNNs) and others. The chapter on applying machine learning to mobile devices examines various approaches, including general-purpose cloud computing, hosted machine learning, on-device learning, and transfer learning. The advantages and challenges of each method should be carefully evaluated based on factors such as privacy, device resources, and deployment flexibility. In summary, as a result of our research and investigations examines the integration of image recognition and machine learning techniques in indoor navigation, highlighting the great potential of these technologies to improve user experience.  
***

##     9.  References

3-Python Libraries References
* [1] Neptune, A. I. "Image Processing in Python: Libraries for Machine Learning."[Online]. 
Available: https://neptune.ai/blog/image-processing-python-libraries-for-machine-learning. [Accessed 12 November 2023]

* [2] "Python Machine Learning Library." Coursera Articles [Online].
Available: https://www.coursera.org/articles/python-machine-learning-library. [Accessed 12 November 2023]

* [3] "Top Python GUI Libraries." AskPython [Online].
Available: https://www.askpython.com/python-modules/top-best-python-gui-libraries. [Accessed 12 November 2023]

* [4]"The Best Python Frameworks for Mobile Development and How to Use Them." ActiveState Blog [Online].
Available: https://www.activestate.com/blog/the-best-python-frameworks-for-mobile-development-and-how-to-use-them/. [Accessed 12 November 2023]

* [5]"Top Python Frameworks." MonoCubed Blog [Online].
Available: https://www.monocubed.com/blog/top-python-frameworks/. [Accessed 12 November 2023]

* [6]"Top 5 Python Libraries and Packages for Numeric and Scientific Applications." Analytics India Magazine [Online].
Available: https://analyticsindiamag.com/top-5-python-libraries-and-packages-for-numeric-and-scientific-applications. [Accessed 12 November 2023]

* [7] "Using File Name,"stackoverflow,[Online].Available:https://stackoverflow.com/questions/20856/recommended-sql-database-design-for-tags-or-tagging [Accessed 10 November 2023]

* [8] "Using a Database,"stackoverflow,[Online].Available:https://stackoverflow.com/questions/48475/database-design-for-tagging [Accessed 10 November 2023]

* [9] "Using a Spreadsheet,"superuser,[Online].Available:https://superuser.com/questions/327574/software-for-quickly-tagging-photo-catalogue-and-export-to-spreadsheet [Accessed 10 November 2023]

* [10] "Data Collection and Preparation for Machine Learning," viso.ai, [Online]. Available: https://viso.ai/computer-vision/data-collection/ [Accessed 10 November 2023]

* [11] "Data Cleansing," Wikipedia, [Online]. Available: https://en.wikipedia.org/wiki/Data_cleansing [Accessed 10 November 2023]

* [12] "Introduction to Convolutional Neural Networks (CNNs)," upGrad Blog, [Online]. Available: https://www.upgrad.com/blog/basic-cnn-architecture/ [Accessed 10 November 2023]

* [13] "ResNet: Residual Neural Networks" databasecamp.de, [Online]. Available: https://databasecamp.de/en/ml/resnet-en#:~:text=Residual%20Neural%20Networks%20(ResNet)%20are,still%20produce%20low%20error%20rates.  [Accessed 10 November 2023]

* [14] "Understanding RNN and LSTM," Medium, [Online]. Available: https://aditimittal.medium.com/understanding-rnn-and-lstm-f7cdf6dfc14e [Accessed 10 November 2023]

* [15] " Densely Connected Convolutional Networks" Researchgate, [Online]. Available: https://www.researchgate.net/publication/306885833_Densely_Connected_Convolutional_Networks [Accessed 10 November 2023]

* [16] D. G. Lowe, " Object Recognition from Local Scale-Invariant Features" iccv99, [Online]. Available: https://www.cs.ubc.ca/~lowe/papers/iccv99.pdf [Accessed 10 November 2023]

* [17] "K-Nearest Neighbors (k-NN)," Wikipedia, [Online]. Available: https://en.wikipedia.org/wiki/K-nearest_neighbors_algorithm [Accessed 10 November 2023]

* [18] - "Convolutional Neural Networks (CNNs)," TensorFlow Documentation, [Online]. Available: https://www.tensorflow.org/tutorials/images/cnn -[Accessed 6 December 2023]

* [19] - "Recurrent Neural Networks (RNNs)," TensorFlow Documentation, [Online]. Available: https://www.tensorflow.org/guide/keras/rnn - [Accessed 6 December 2023]

* [20] - Autoencoders: “An Introduction to Autoencoders” [Online]. Available: https://arxiv.org/abs/2201.03898 [Accessed 11 December 2023]
    
* [21] - “An Introduction to Autoencoders” [Online]. https://arxiv.org/abs/2201.03898 [Accessed 11 December 2023] 

* [22] - Spatial Pyramid Matching (SPM): “Beyond Bags of Features: Spatial Pyramid Matching for Recognizing Natural Scene Categories” [Online]. (https://ieeexplore.ieee.org/document/1641019) [Accessed 11 December 2023]

* [23] - G. Csurka, C. R. Dance, L. Fan, J. Willamowski, C. Bray, "Visual Categorization with Bags of Keypoints," ECCV 2004, [Online]. Available: https://www.cs.cmu.edu/~efros/courses/LBMV07/Papers/csurka-eccv-04.pdf - [Accessed 6 December 2023]

* [24] - K. Cho, B. Van Merriënboer, C. Gulcehre, D. Bahdanau, F. Bougares, H. Schwenk, Y. Bengio, "Learning Phrase Representations using RNN Encoder-Decoder for Statistical Machine Translation," EMNLP 2014, [Online]. Available: https://arxiv.org/abs/1406.1078 - [Accessed 6 December 2023]

* [25] - A. Vaswani, N. Shazeer, N. Parmar, J. Uszkoreit, L. Jones, A. N. Gomez, Ł. Kaiser, I. Polosukhin, "Attention is All You Need," NeurIPS 2017, [Online]. Available: https://arxiv.org/abs/1706.03762 - [Accessed 6 December 2023]

* [26] - L. Breiman, "Bagging Predictors," Machine Learning, 1996, [Online]. Available: https://link.springer.com/article/10.1007/BF00058655 -[Accessed 6 December 2023]

* [27] - D. C. G. Lima, A. A. C. Albuquerque, D. Menotti, "A Comprehensive Review of 3D Convolutional Neural Networks," Signal Processing: Image Communication, 2020, [Online]. Available: https://www.sciencedirect.com/science/article/pii/S0923596520300976 - [Accessed 6 December 2023]

* [28] - Processing Foundation, "Draw," [Online]. Available: https://processing.org/reference/draw_.html - [Accessed 6 December 2023]

* [29] - A. Krizhevsky, I. Sutskever, G. E. Hinton, "ImageNet Classification with Deep Convolutional Neural Networks," NeurIPS 2012, [Online]. Available: https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks.pdf - [Accessed 6 December 2023]

* [30] - Hollemans, Matthijs. "Machine Learning on Mobile: On the Device or in the Cloud?" 16 February 2017, MachineThink[Online].
Available: https://machinethink.net/blog/machine-learning-device-or-cloud/.

* [31] - Kumar, Yogesh and Kaul, Surabhi and Sood, Kanika, Effective Use of the Machine Learning Approaches on Different Clouds (March 19, 2019). Proceedings of International Conference on Sustainable Computing in Science, Technology and Management (SUSCOM), Amity University Rajasthan, Jaipur - India, February 26-28, 2019, Available at SSRN: https://ssrn.com/abstract=3355203 or [http://dx.doi.org/10.2139/ssrn.3355203](https://dx.doi.org/10.2139/ssrn.3355203)

* [32] -Fergus, Paul, and Chalmers, Carl. "Deploying and Hosting Machine Learning Models." In: Title of the Book, First Online: 19 July 2022. Springer, 2022[Online].Available: https://doi.org/10.1007/978-3-031-04420-5_13. 

* [33] - Google. "On-Device Machine Learning."[Online]. Available: https://developers.google.com/learn/topics/on-device-ml/learn-more.

* [34] - Lu, Jie, Behbood, Vahid, Hao, Peng, Zuo, Hua, Xue, Shan, ve Zhang, Guangquan. "Transfer learning using computational intelligence: A survey." Expert Systems with Applications, cilt 42, 2015, sayfalar 311-322. DOI: 10.1016/j.eswa.2014.09.016. [Online].Available: https://www.sciencedirect.com/science/article/abs/pii/S0950705115000179. 

* [35] - Chu YC, Wang X, Yang Y, et al. Smartphone-based artificial intelligence using a transfer learning algorithm for the detection and diagnosis of middle ear diseases: A retrospective deep learning study. eClinicalMedicine 2023;35:101097. DOI: 10.1016/j.eclinm.2022.101097. [Online].Available: https://link.springer.com/chapter/10.1007/978-3-031-04420-5_13
***
