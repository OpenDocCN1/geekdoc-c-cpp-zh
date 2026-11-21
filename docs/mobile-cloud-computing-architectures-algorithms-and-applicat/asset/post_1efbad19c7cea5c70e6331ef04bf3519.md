
support the system and increases the range of applications and sensing field. The users need not be preoccupied with sensing the data, but system designers should carefully make a system that is only activated if predefined conditions have been satisfied. In the opportunistic approach, data quality is low and suffers from high data-miss rates because the exposure time for sensors may not be sufficient. In the opportunistic approach, missing sensing data is unavoidable in terms of time and space. WSN nodes are homogeneous and fixed, whereas users monitor different target areas by moving dynamically during each period in mobile phone sensing.

### 7.6.2 Participatory Sensing

Participatory sensing (PS) is an improvement on static WSN. Its deployment cost is very low in participatory sensing because it enhances existing sensing and communication infrastructure. Because of the mobility of the cell phone, it can cover different areas [19], and because sensors are already embedded into cell phones, it affords economies of scale. Because of the availability of app stores, it became easy to develop and deploy applications in the mobile phone. In PS, people take part directly in the sensing loop, and the applications dramatically improve our daily lives. The sensing tasks by mobile sensors are triggered manually. In PS, the custodian has the opportunity to serve an application request without considering personal interest. People interfere in the sensing system to make decisions about data sharing, and privacy mechanisms should be allowed to impact data fidelity. PS is based on a preplanned system. A person interested in particular applications can install them into his or her mobile, and the sensing operation is triggered by him or her depend on the condition. In PS, to meet the requests made by applications, people continuously coordinate with the sensing system, and critical decisions are made on sensing the target, location, and data [3]. The system is simplified, as complex operations are solved by the intelligence of the person, and high data quality is assured through users who are actively engaged in data collection. In PS, the burden is on the user and needs a support mechanism to encourage user activity.

For large-scale sensing, these features make it difficult to achieve using PS. PS is also a part of urban sensing and is used to organize less complex trustworthy ad hoc applications that can be implemented in a metropolitan area. The applications are specific in nature, such as a GIS-based noise detection application, transport system, and so on. The steps of PS are shown in Figure 7.9. A public transport operator creates timetables, which contain other statistical information that does not reflect actual traffic conditions [20]. Mobile participatory sensing enhances the basic application with real-time updates that allow the crowd to collect the required data.

![](img/d3b5170e189cada47beca3ef7379bd74_202_0.png)

FIGURE 7.9 Steps of participatory sensing.

## 7.7 Application

Appropriate and real-time health monitoring of patient is very challenging and important issue nowadays. In a conventional healthcare system, nurses monitor the patient’s health, record the data, and forward the data to doctors and other medical staff. All processes are manual. So, the delay or latency is the main drawback of this approach. In case the patient’s health deteriorates rapidly, an emergency may occur, which may need real-time health monitoring without delay. To make this possible, an SMCC can be introduced in a conventional healthcare system. As SMCC is a combination of WSN and CC with mobile, we can attach sensors to the patient's body or with various kinds of medical devices such as x-ray, ECG, or MRI. The sensor node will collect the data and send them immediately to the cloud through mobile devices. Then, doctors and other medical staff can access those data in no time from the Internet through their terminals without any latency. The benefits of the new approach over the existing approach are the system architecture and security issues. Examples are Microsoft's Health Vault and IBM's Smart Health. They provide a cloud solution to health monitoring on a very large scale throughout the world. The traditional scenario of health care is as follows:

- 1. A nurse or other medical staff collects patient's data and writes the information down on paper.
- 2. Notes are submitted to a terminal for data entry.
- 3. The collected data are stored in a database server where they are organized, indexed, and able to be accessed through an interface.
- 4. Doctors and medical staff are able to access this information through an interface of any application.

The main drawback is the latency between data gathering (1) and information access (4). Real-time monitoring of a patient is not possible here. Besides, this scheme is inaccurate, as there is possibility of wrong input.

### 7.7.1 A Complete Architecture of Health Service Model

In Figure 7.10, a health service model is described. The main components of this model are the following:

- 1. Sensor module: Physical health sensors are used to measure the blood pressure, ECG, temperature, and other parameters. These data are extracted, transformed, and loaded from the sensor to the attached medical equipment. Software is loaded into the equipment to collect and process data locally. Then, the data are transmitted over the wireless network to “cloud services” [21].

![](img/d3b5170e189cada47beca3ef7379bd74_203_0.png)

FIGURE 7.10 Detailed architecture of a healthcare system using sensor mobile cloud.

- 2. Exchange service application: This module organizes the patient's overall data related to the disease. It acts as a broker [22] between the local medical equipment and the remote cloud services. There are two main functions of this module:
  - a. It is employed as an access point.
  - b. It allows medical equipment to preprocess and store sensed data locally (e.g., the data is aggregated, filtered, and analyzed before the transmission to the cloud).

- 3. Content service application: These are the common interfaces used to provide information to doctors and other medical staff.

- 4. Utility computing provider: This module is responsible for providing physical infrastructure to store data, processing, and content delivery services.

### Advantage of the scenario:

- This model facilitates continuous real-time data collection.
- Human interruption is eliminated and there is no possibility of erroneous data collection and data transmission to the database.
- Wireless sensors are easily deployed, as there is no fixed architecture of sensor network. Sensors attached to medical devices obviate the necessity of manual data gathering and data entry on the medical system.
- Computer resources available in the cloud are responsible for organizing, indexing, making the data accessible, and distributing the data to doctors and medical staff.

## 7.8 Challenges of Sensor Mobile Cloud Computing

- 1. Wireless communication: Though in wireless communication, the signals interact with personal digital assistants, the signal paths get blocked, and noise and echoes are introduced, causing more obstacles in wireless communication than in wired communication. As a result, wireless communication is characterized by lower bandwidths, higher error rates, and more frequent spurious disconnections. Hence for retransmissions, communication latency increases [1].

- 2. Software development: Designing software for a networked system for different applications in the mobile phone platform is a challenging process [22] without having the knowledge of the underlying hardware.

- 3. Poor resources in mobile devices: Mobile devices are resource-poor compared with static elements [2]. Computational resources such as disk capacity, processor speed, and memory size are limited due to fixed power consumption and weight limitations.

- 4. Finite energy resources: Battery life of every mobile device is fixed according to the hardware specification. Power consumption should be taken into consideration when developing hardware and software for mobile devices.

- 5. Costing and charging issues of cloud computing: Cloud consumers must be aware of the tradeoffs between integration, computation, and communication [3]. Migration of different applications to the cloud can significantly increase the cost of data communication. Since resources used for computation are likely to be high, the cost per unit of computing drastically increases. An elastic resource pool for intensive customization, performance, and security enhancement is necessary for simultaneous user access, and dealing with complexities increases charges to the customer.

- 6. Security issues: There is no doubt that putting data, running software on a remote machine's hard disk, and using its CPU appear daunting to many. Well-known security issues such as data loss, phishing, botnet [3] (running remotely on a collection of machines) pose serious threats to organization's data and software.

- 7. Data availability: Failure of Internet connectivity is a major risk to running an application in the cloud computing environment [23], especially in unnatural circumstances such as disasters. As applications are accessed by the mobile phones, they are dependent on Internet access for communication. In addition, if vulnerability is identified in a particular service provided by the cloud service provider, the application may have to stop all access to the cloud service provider until they could be secured, so that the vulnerability is resolved.

- 8. Low bandwidth: The main concern for mobile computing is the low bandwidth; wireless networks have much lower bandwidth than wired networks [20].

- 9. Bandwidth variation is high: Mobile devices have problems of greater variation in network bandwidth. Applications can assume high bandwidth and operate when plugged in or can assume low bandwidth or adjust with resources that are available.
