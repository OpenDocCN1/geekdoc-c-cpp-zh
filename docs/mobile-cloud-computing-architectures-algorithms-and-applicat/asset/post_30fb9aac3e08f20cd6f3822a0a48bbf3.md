
device. It is not always that offloading will be to a remote cloud, but it can be to a local cloudlet or to the collective resources of mobile devices in the local vicinity.

The motivation behind MCC is simply to remove the existing drawbacks of mobile computing. There are several limitations of mobile computing discussed, which are as follows [1–3]:

- 1. Limited battery life of mobile devices: Because of the mobility of the device, it is impossible to find an external power source every time. Mobile devices have to rely on the internal battery, which has a charge life of only a few hours, in most cases. If computation is continuous or various applications are running continuously, battery will drain soon.

- 2. Limited storage capacity of mobile devices: Each mobile device has a limited amount of internal memory. A well-configured smartphone has only 8 GB of internal memory, and a laptop has 500 GB of storage. Though they can be expanded using external memory, in case of organizational data backup, they are insufficient.

- 3. Limited processing power of mobile devices: Smartphones have ARM processors, which are capable of running only small and a limited number of applications. Though laptops have i3, i5, and i7 type 3G high processing units, often they are not affordable due to their high cost. Processors are an irreplaceable part of a mobile device, so if anyone wants to upgrade it, it may not be possible.

- 4. Low bandwidth: In mobile computing, EDGE, GPRS, and GSM technologies have very low bandwidth. Though 3G and 4G technologies such as HSPA, WCDMA, LTE, and so on, are popular, they are available only in a limited number of cities/towns, at too high a cost.

All these problems can be solved only by a cloud platform with MC. Cloud is a very large, virtualized, shared resource or infrastructure that has the capability of computing, analyzing, and warehousing a large amount of data. Cloud serves its clients on an “on demand,” “pay as you use” basis, in much the same way as using electricity from a service provider. Because of the elastic nature of cloud, a client can get the desired amount of service as his or her requirements change, and with a high-speed Internet connection, the user can get seamless service from cloud providers. Hence, MCC has become much more feasible than MC.

## 3.3 Architecture of Mobile Cloud Computing

### 3.3.1 Service-Oriented Architecture

The service-oriented architecture (SOA) of MCC consists of three layers [3], as shown in Figure 3.2.

![](img/d3b5170e189cada47beca3ef7379bd74_80_0.png)

FIGURE 3.2 Service-oriented architecture of mobile cloud computing.

SOA of MCC consists of the following components [3]:

- 1. Mobile network: A mobile network contains mobile devices and network operators. Mobile devices may be smartphones, PDA, satellite phones, laptops, and so on. They are connected to the network operator via the BTSs (base transceiver stations), access points, or satellites. They establish and control the connection between the functional interface between mobile device and network operator. A mobile device’s request and information, such as ID and location, are transmitted to the central processor and servers of the network providers. Here, operators provides various services such as AAA (authentication, authorization, and accounting) based on the HA (home agent) and subscriber data stored in database.

- 2. Internet service: Internet service plays the role of a bridge between the mobile network and cloud. Subscriber requests are delivered to the cloud via a high-speed Internet service. Using wired connections or advanced 3G or 4G technologies such as HSPA, UMTS, WCDMA, LTE, and so on, the user can get seamless service from cloud.

![](img/d3b5170e189cada47beca3ef7379bd74_81_0.png)

FIGURE 3.3 Service model of cloud computing.

- 3. Cloud service: After getting all the requests from the users, the cloud controller processes the requests and provides service to them according to their requirements. Cloud has a few service providing layers, as shown in Figure 3.3. These service layers are discussed as follows:

  - a. Data center layer: Data center provides the hardware facilities and infrastructure for the cloud. In a data center, there are several servers connected with high-speed networks and high power supply. Normally, they are built in less populated places with a low risk of disasters.

  - b. Infrastructure as a service: IaaS resides on the top of the data center layer. It provides storages, servers, networking components, and hardware to its clients on a 'pay as you use' basis. It has an elastic nature, so infrastructures can be expanded or shrunk dynamically according to user demands. Amazon EC2 and S3 are examples of IaaS.

  - c. Platform as a service: PaaS provides an integrated environment or platform for users to build, test, and deploy several applications. Any kind of platform such as Java, .NET, PHP, and so on, are available. Google App Engine, Microsoft Azure are examples of PaaS.

  - d. Software as a service: SaaS is a software delivery model provided by application service providers (ASPs). Software and the associated data are centrally hosted on the cloud. SaaS can provide numerous kinds of software solutions such as CRM, ERP, MIS, HRM, and so on, on demand without any dedicated installation in client site.

This way, in mobile cloud computing, data storage and computations are moved into the cloud, and the user gets seamless, on-demand service without having to worry about battery life or the processing power of mobile devices.

## 3.3.2 Agent-Client Architecture

In this architecture, mobile devices are not connected to the cloud directly. They are connected to the cloud via some agents such as femtocell [4], cloudlet [5], or both, as shown in Figure 3.4. MCC is all about wide area network (WAN) and cloud. Usually, clouds are situated at a long distance from the users, so there are chances of delay or cost inefficiency. These agents can fulfill the user demand with high bandwidth, low latency, and low cost. Only when the demands are not fulfilled by the agents will the request go to the cloud. The architecture is shown in Figure 3.4. Here, M1, M2, M3, and M4 are the mobile devices that are not directly connected to cloud but via agents such as femtocell, cloudlet, or both.

**Cloudlet:** Cloudlet [5] is a resource-rich computer or cluster of computers that is trusted and well connected to high-speed Internet and available to mobile devices. When a user does not want to offload any task directly to cloud due to delay or cost, he or she can offload it to the nearest available cloudlet. If the device cannot find any cloudlet available, then it will send its request to the cloud or, in the worst case, complete the task with its own resources. Thus, a user gets real-time response by low-latency, one-hop, high-bandwidth, and low-cost access to cloudlet.

**Femtocell:** Femtocell [4], well known as the “home base station,” is the smallest version of traditional macrocells. Femtocells are deployed indoors to provide good coverage [6–8]. Mobile devices are connected to femtocells, and femtocells

![](img/d3b5170e189cada47beca3ef7379bd74_82_0.png)

FIGURE 3.4 Client-agent architecture of MCC.

are connected to the mobile network with residential DSL, cable broadband, optical fibers, or wireless last-mile technologies [9–11]. Femtocell access points can implement cellular technologies such as UMTS/HSPA/LTE and mobile WiMax. So, they can provide seamless 3G and 4G service to the user and can be used to connect mobile devices with a cloudlet or cloud. As it gives higher bandwidth, the user will face very little latency to offload tasks to a cloud or cloudlet.

## 3.3.3 Collaborative Architecture

Nowadays, smartphones are operated independently using their local computing, sensing, networking, and storage capabilities. When data are shared with other devices through a centralized server or cloud, it requires expensive upload and download. It can be avoided by collaborative computing [3]. In this architecture, resources of a mobile device are used by considering the device as a part of a cloud. The cloud server may be the controller and scheduler for collaboration among the devices. By combining smartphone data and computing, a smartphone cloud can be generated. Mobile applications can utilize these resources of the smartphone cloud, so processing of mobile data in a smartphone cloud can remove the bottlenecks of global network and the limitation of offloading data to a remote server. In Figure 3.5, the collaborative architecture of MCC is shown, where M1, M2, M3, and M4 are the mobile devices, and M2, M3, and M4 have formed a smartphone cloud and M1 is using it.

Smartphones such as androids or iPhones support cloud computing. Hyrax [12] is a platform based on Hadoop, and supports cloud computing on an Android smartphone. Hyrax allows client applications to conveniently utilize data and execute computing jobs on networks of smartphones and heterogeneous networks of phones and servers. By scaling with the number of devices and tolerating node departure, Hyrax allows applications to use distributed resources abstractly and exactly as the cloud. Using an x86 virtual machine, different applications can run from the BOINC server to an Apple iPhone, which integrates the grid computing framework. By this technique, an iPhone can support the CC approach.

![](img/d3b5170e189cada47beca3ef7379bd74_83_0.png)

FIGURE 3.5 Collaborative architecture of MCC.
