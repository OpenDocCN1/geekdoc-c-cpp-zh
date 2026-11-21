
become the daily need of common people too. If you want to video chat with your nearest contact, there are Skype, Yahoo Messenger, etc. In these cases, real-time streaming of images is done to provide seamless connectivity. Cloud computing gives a new approach in which the required bandwidth is supplemented to the cloud nodes for real-time communication. This implies that a specific user might be served media from different sources. Multipath RTP (real-time transport protocol) [20] can be used to optimize transmission.

## 2.12 Data Management

The major issue of cloud computing is providing security to users who store their data on the cloud. The privacy policies should be maintained by the cloud-hosting company. Data management in the cloud is a vital issue in cloud computing. Storing personal data in remote cloud servers brings various questions regarding security, privacy, trust, data portability, and interpretability [21].

### 2.12.1 Data Storage and Access on Cloud

Cloud makes it possible to store, retrieve, and access data anywhere anytime. As in Gmail, it has a 15 GB capacity of storage and users can access all data from anywhere through the Internet. Dropbox, SkyDrive, and iCloud are examples of storage space in cloud. In private cloud, data storage capacity is bigger. People can store large amounts of data by investing much less than traditional systems (pay-per-use concept) and access the data whenever required by multiple application servers [22]. Sometimes, it faces bandwidth and connectivity problems, but it can be removed by locally storing parts of data or full data on cache-based nonvolatile memory when accessing those data on cloud.

### 2.12.2 Data Portability and Interoperability

Migrating data among different application programs, computing environments, or cloud services is called portability of data. Customers of cloud do not want to be bounded within a single cloud provider. They would love the freedom of moving among clouds, from private to public and back to private. Interoperability gives cloud users the freedom to switch from one cloud service provider to another as their needs for computation may grow or shrink from time to time, and as a result, migration is needed to take place to cut the cost.

## 2.13 Quality of Service

Quality of service (QoS) has a special role in the service-oriented distributed system to effectively reserve resources. QoS is the most important topic in a distributed system and is often regarded as the resource reservation technique to achieve a certain level of performance and availability of services. Simply QoS provides priorities to different applications to guarantee the expected level of performance. The required QoS can be achieved by managing packet loss, delay, delay jitter, and bandwidth parameters on a network. Dell provides software, Scrutinizer NetFlow Traffic Analyzer [23], which quickly pinpoints the source of jitter, packet loss, latency, or a misconfigured network, visualizes real-time or archived application traffic data, and analyzes traffic in high-throughput environments.

## 2.14 Resource Utilization

A computer’s own resources are specific to it. On the other hand, the resources owned and controlled by other networked computers are referred to as global or remote resources. In a cloud computing environment, resources could be storage space, processors, and the like. Resource management encompasses space management, process synchronization, and time management.

_Resource sharing:_ A computer can request an appropriate service from the cloud by sending a request message over the communication network. Both hardware and software resources can be shared efficiently.

_Modular expandability:_ In a cloud computing system, modular expansion of resources without replacing the entire system is the built-in feature.

_Resource utilization:_ Resource utilization includes how to make both local and global resources available to users in an efficient and effective manner and this process is done in the following ways:

- **Data migration:** In this process, data are brought and computed to the location of computation through the network, and after the computation, the resultant sets of data are brought back to the original location from where the data had come. This is a technique by which the remote resources are utilized efficiently. But security and trust are important factors in this case because these data may be confidential and need to be protected from malicious users.

- **Computation migration:** In this technique, computation, instead of data, migrates from one location to another. In computation migration, part of the current thread is moved to the processor where the data reside. At the remote processor, the thread portion executes on the data, which are also in the cloud or in remote storage. This, in turn, makes subsequent access in the thread portion local.

- **Distributed scheduling:** In this technique, processes are migrated from one location to another. When the first machine or processor where the process originated is overloaded or it does not have necessary resources to execute that process, the process is transferred to another location for execution.

## 2.15 Applications of Cloud Computing

Cloud computing, in the simplest way, is said to be the next stage in the evolution of the Internet. Cloud computing can make it possible to access applications from anywhere. In cloud computing, the virtualization technique provides good support to resource utilization.

### 2.15.1 Mobile Cloud Computing

Simply stated, mobile cloud computing refers to an infrastructure where data storage and data processing happen outside the device. Mobile cloud application gives this kind of opportunity to computing power and storage of data away from mobile phones.

### 2.15.2 Healthcare

E-health, which employs wireless and mobile technologies for the attainment of health-related goals, can prove to be the next big thing in the field of delivering health services all over the world. A number of aspects are responsible for bringing about this transformation. These comprise rapid breakthrough in the field of mobile applications, the increase in opportunities for the amalgamation of present e-health services with mobile health, and persistent advancements in the expansion of mobile cellular network. Figure 2.12 shows the scenario of an e-healthcare system.

### 2.15.3 Cloud Gaming

Cloud gaming, also called gaming on demand, is a kind of online gaming. Presently, there are two varieties of cloud gaming: cloud gaming involving video streaming and cloud gaming involving file streaming. Cloud gaming focuses on providing continuous and uninterrupted play ability to end users across different devices. Very soon gaming technologies such as NVIDIA GRID, which is cloud based, will enable end users to play video games directly from the web. The cloud servers of GRID provide 3D games, encode the frames immediately, and send the outcome to the wired/wireless Internet connection.

Gaming as a service provided by NVIDIA GRID has huge untapped advantages over conventional gaming systems, as shown in Figure 2.13. Cloud gaming has superiority with respect to quality as well as economy. Cloud gaming employs a system in which the games execute on cloud servers, and the end users connect via networked slim clients. The slim clients are portable and are easily ported to resource-restricted platforms such as cellular devices. Cloud gaming makes gaming ubiquitous, and developers can improve the games according to varying configurations of PCs.

![](img/d3b5170e189cada47beca3ef7379bd74_73_0.png)

![](img/d3b5170e189cada47beca3ef7379bd74_74_0.png)

FIGURE 2.13 Gaming using cloud computing.

### 2.15.4 Storage

APIs provide easy access to cloud storage, but through superior features, power and flexibility can be attained. APIs can be accessed via XML or JSON or other programming languages. Cloud storage can be used to access static objects as well as for data storage. Big Query and App Engine are some of the popular cloud storage services. Authentication, speed, and flexibility are among the advantages of accessing data using cloud storage services.

## 2.16 Conclusion

Cloud computing has brought a revolution in the field of computation. Cloud is a cluster of computers with a virtually huge storage capacity, unlimited resources, and processing ability. Cloud computing is related to utility computing where services are provided as utility to users who use them on a pay-per-use basis. In this chapter, we have discussed the evolution, architecture, and applications of cloud computing. A case study of creating a cloud environment is also described in this chapter.

## Questions

- 1. What does “cloud computing” mean? What are the components of cloud computing?
- 2. What is virtualization? How is cloud computing related to virtualization?
- 3. Explain the service models of cloud computing.
- 4. Discuss the characteristics of cloud computing.
