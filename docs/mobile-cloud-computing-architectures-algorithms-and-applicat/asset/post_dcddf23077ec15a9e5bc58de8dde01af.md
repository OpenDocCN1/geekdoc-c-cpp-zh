
by means of reporting time and successive snapshots of GPS position, the route actuation, through instructions received by the onboard navigators from the navigator server. The navigator server, implemented in the Internet cloud, does the rest. It computes the traffic pattern from the destination ID carried by each onboard navigator message, determines optimal incremental routes, and dispatches such routes to the onboard navigators.

## 13.5 Pervasive Forensic Analysis

Digital forensics is a process to find legal evidence from computers and digital storage media. There are a number of commercial and open source tools for digital forensics investigation. Current forensic investigation requires correlative analysis of multiple devices and previous cases. Considering the benefits of MCC, the forensic service based on MCC could be a good solution to the problems faced by today’s forensic tools. Typical forensic tools include a lot of functions for examining data on media, such as Windows registry reviewing, password cracking, and keyword searching. Today’s tools running on a single system have limitations on forensic investigation because they need an extremely long time and computational power to analyze the growing size of digital devices. Additionally, the proliferation of operating systems and file formats causes another problem by dramatically increasing the complexity of data exploitation and the cost of tool development. Current forensic investigation requires correlative analysis of multiple devices and previous cases. Forensic cloud has been developed to show more feasibility in forensic analysis.

### 13.5.1 Pervasive and Collaborative Analysis

Many investigators apply numerous devices, for example, mobiles, personal computers, or notebooks, each of which is most prone to run on different operating systems and contain specific data and content. This makes it difficult for the investigators to easily access or share evidence data across devices or to maintain unified data. Productivity in forensic investigation can be improved by cooperating with other examiners and by sharing the evidence [5]. Mobile forensic analysis based on cloud computing enables collaborative investigation to be available anytime at any place. Providing data visualization based on behavior-based analysis and correlative analysis and supporting mobile-based forensic environment could be possible by developing a forensic service framework based on cloud computing.

### 13.5.2 Forensic Cloud

The technology of digital forensic investigation has been quickly changing, and today’s digital forensic utensils have some problems in systematically answering the challenges. A new concept called forensic cloud has been developed as a new platform in digital forensics, as shown in Figure 13.3 [5]. The aim of forensic cloud is to enable forensic examiners to concentrate on the investigation process by separating technology from investigation. In order to implement this concept, the following requirements should be met:

- High-speed processing of basic forensic functions such as imaging, analyzing and searching, password cracking, etc.
- Supporting user mobility
- Secure data access

![](img/d3b5170e189cada47beca3ef7379bd74_336_0.png)

FIGURE 13.3 Forensic cloud architecture. (From Lee, J., Pervasive forensic analysis based on mobile cloud computing, Third International Conference on Multimedia Information Networking and Security, Shanghai, China, IEEE, 2011, pp. 572–576).

### 13.5.2.1 Framework Design

The framework to implement mobile forensic analysis based on cloud computing is presented in this section. One of the important applications is the forensic index-based search. While it takes a long time to construct a database, it takes a short time for query processing and responding to the query. The framework has four layers: platform layer, data processing layer, front-end layer, and client layer.

### 13.5.2.1.1 Platform Layer

The platform layer lies at the bottom of the framework and is composed of distributed systems. In particular, Apache Hadoop is installed to manage the distributed systems. Hadoop provides various kinds of features for reliable and scalable distributed computations. An application developed on Hadoop can be easily migrated onto other Hadoop systems on cloud. For example, it is likely to run Hadoop on Amazon EC2 and S3. For the availability of Amazon Elastic Map Reduce services, applications based on Hadoop can be executed on that service without any alteration.

### 13.5.2.1.2 Data Processing Layer

This layer comprehends a lot of modules for establishing forensic analysis application. There are the N-gram tokenizer and pattern analyzer for creating index token. A file filtering component is used to extract plain text from various file formats such as .pdf, .doc, .zip, and the like. Additionally, a virtual file system library is essential to mount and deal with forensic imagery, which is obtained by the procedure in which the complete drive contents are imaged to a file and checksum values are considered to confirm the integrity of the image file. The inverted index is an index data structure where data are stored through mapping in a database file, or in a set of documents. Producing and navigating the inverted index structure is an important part of the index search procedure.

The inverted indexing component holding distributed computing is requisite to afford quick and full text searches on enormous data. The security resolutions, such as user authentication and access control, are offered because security might be a severe concern over digital forensic investigation on mobile devices. In addition, other components for exceptions handling and system protection are required to provide consistent distributed computation.

### 13.5.2.1.3 Front-End Layer

To support various applications, there are many servers present in the front-end layer. Clients send a request to the server for an application, and the server responds to the client with a suitable result.

### 13.5.2.1.4 Client Layer

There are three types of end users in the client layer: Windows application for the lab analysis, web application for the remote analysis, and mobile application for the pervasive analysis.

## 13.6 Mobile Learning

A mobile learning (M-learning) system consists of mobile devices and cloud computing and is implemented for supporting education systems. The main purpose of M-learning is that users can get information from centralized but shared resources anytime and anywhere they want to read without any cost. M-learning is an arrangement in which one can study any topic through any resource without the requirement of storing everything in their device. On the basis of payment, the services from the data centers of the cloud can be utilized for learning preferred topics over a mobile phone from any remote area [6].

### 13.6.1 Mobile Learning Procedure

People have to register first to access the M-learning system from cloud and study the regulations to use it via web. M-learning can also be downloaded and installed in the mobile as an application. People can access the information over the cloud through GPRS/Wi-Fi. Users can choose a particular topic among various topics. The data might be text documents, audio, and video files, which will be buffered from the cloud to the mobile user and downloaded in the mobile as per the availability of the memory capacity of the mobile. Two important sections of M-learning are cloud model and client model [6].

### 13.6.1.1 Cloud Model

The M-learning server associated with a huge database is situated at cloud. Registered users access the cloud through their PDAs. In this way, following an authentication check, the required information is shared from the server as per the client request. The process flow of mobile learning is shown in Figure 13.4. Storage is used to cache data and distribute the information among clients. Memory management refers to the organizing and managing of the data coming from the cloud to mobile subscribers. The process layer interacts with security firewalls and memory management.

### 13.6.1.2 Client Model

The client model depicts the user side. Registered users are allowed to download the application and install in their mobile phones. The users connect with the cloud with the help of GPRS/Bluetooth/Wi-Fi in their devices. They search for different subjects and select topics as per their area of interest. All the information related to that topic is downloaded to their
