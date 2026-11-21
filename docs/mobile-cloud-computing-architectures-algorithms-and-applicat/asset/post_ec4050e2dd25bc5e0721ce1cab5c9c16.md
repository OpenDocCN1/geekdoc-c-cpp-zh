
![](img/d3b5170e189cada47beca3ef7379bd74_156_0.png)

FIGURE 5.21 Mobile ad hoc cloud architecture.

which at that particular time runs the same task. The architecture of the ad hoc mobile cloud is shown in Figure 5.21, which consists of five functional components [24]:

- 1. Application manager
- 2. Resource manager
- 3. Context manager
- 4. P2P component
- 5. Offloading manager

The functions of the different parts forming the architecture of a mobile ad hoc cloud [24] are given in Table 5.11.

When a client needs to use a service without any delay, it checks for accessibility of connection with the cloud. If the connection is engaged, it initiates the process of forming a mobile ad hoc cloud, which consists of various domains, each of which consists of varied mobile devices with various computational abilities [30]. A mobile ad hoc cloud is formed with a number of mobile devices residing near the client device. The client commences the process of forming the mobile ad hoc cloud. The devices of one domain form more domains by connecting with other devices that are in their neighborhood. Devices in the domain are interconnected among each other for executing a task in unison. Each device in the mobile ad hoc cloud is connected to the cloud depending upon the availability connection. The formation of a mobile ad hoc cloud is pictorially depicted in Figure 5.22. In Table 5.12, the process of mobile ad hoc cloud formation is described.

The number of mobile devices that forms a domain depends on the capacity of the wireless network connecting the device to the domain.

### TABLE 5.11 Functions of the Constituent Parts of a Mobile Ad Hoc Cloud

- 1. Application manager performs the task of initiating the application and changing the application to incorporate characteristics for offloading such as creation of proxy and RPC support. The application manager also scrutinizes the profiles that are created by the resource manager to check whether an instance of the virtual cloud needs to be created or not.

- 2. Resource manager monitors the resource usage on a local device. For each application, a profile is generated to record the number of remote devices needed for developing a virtual cloud. These profiles are monitored by the application manager as mentioned in Step 1.

- 3. Context manager performs synchronization of the contextual information received from the context widgets. It makes the received information accessible to other processes. It has three subcomponents:
  - a. Context widgets: These handle communication with the information sources.
  - b. Context manager: This extracts new context from the received information.
  - c. Social manager: It keeps track of various relationships among the users.

- 4. The P2P component sends a warning to the context manager if a new device is integrated into the environment or if an active device leaves the environment.

- 5. The offloading manager sends out and manages tasks from the current mobile device to the neighboring mobile devices, accepts, and processes tasks from the remote devices.

![](img/d3b5170e189cada47beca3ef7379bd74_157_0.png)

FIGURE 5.22 Formation of mobile ad hoc cloud.

### TABLE 5.12 Formation of Mobile Ad Hoc Cloud

| No. | Description |
| :--- | :--- |
| 1 | A mobile device X might be connected with its peer Y by means of one network connection. Y might be connected by another device Z, which is not in the vicinity of X. |
| 2 | Devices X and Y form one domain, while Y and Z form another domain. |
| 3 | Thus connecting the device between X and Z is Y. |
| 4 | If device X requires service of Z, the connecting device Y can be used for communication between the devices providing the service. |
| 5 | In this manner, many devices can be connected together to avail the service. The client device can know about the devices of the other domains with the help of the discovery module. |

## 5.8.2 Functioning of Mobile Ad Hoc Cloud

The proposed framework [30] has basically three functions: service discovery, offloading decision, and seamless service. The services provided by the system and the interaction between modules in client and peer devices for the purpose of providing service to the users are depicted in Figure 5.23. The service discovery module helps the client device to find different devices accessible in the mobile ad hoc cloud [30]. This module is connected between the client and peer device so as to discover various services offered by the peer device. The seamless service modules of the client and the peer interact to decide on continuing the service based on the accessibility of connections. Applications and data can be offloaded either to the mobile ad hoc cloud or to the default cloud for execution. Offloading decisions are influenced by the bandwidth, device, and application characteristics [30]. The offloading module interacts with the service discovery and seamless service modules to take the appropriate offloading decision.

![](img/d3b5170e189cada47beca3ef7379bd74_158_0.png)

FIGURE 5.23 Interaction between modules forming the architecture of mobile ad hoc cloud.

| Unique ID | Service offered | Computation capability | Network characteristics | Distance | Available energy |
|---|---|---|---|---|---|

The three basic functions of a mobile ad hoc cloud are considered to be modules, as described in the following sections [30].

### 5.8.2.1 Module 1: Service Discovery

Every device in a domain has various services to offer. The services provided by a device are advertised using a discovery message. Through service discovery, a device in a domain can know about the availability of the service in another domain. When a device enters a mobile ad hoc cloud, the discovery message is advertised. The message is received by all other devices, and they update their service discovery table. The structure of the discovery table is shown in Table 5.13.

- **Unique ID**: It identifies a particular service in mobile ad hoc cloud.
- **Service offered**: It specifies the service that is ready to be offered by the device.
- **Computational ability**: It specifies the processing capability of the device such as the type of processor, memory capacity, and so on.
- **Network characteristics**: It specifies the medium through which it is connected to another network and bandwidth details.
- **Distance**: It specifies the hop count to reach the device when it is advertising. The initial value is set to 0. This value is updated by every device once the message is received. If the received hop count is zero, the device updates the distance by 1. It helps to know how many hops are needed to reach the device.
- **Available energy**: It specifies the energy required to provide service to the other devices in order to assign weights to the devices while deciding whether to offload the contents.

Every device circulates the service discovery table to the devices with which it is connected. On receiving the table, the recipient device compares it with its own table and updates the information accordingly. This table is used by the device to make an appropriate decision on selecting the device for availing the service.

### 5.8.2.2 Module 2: Seamless Services

To provide seamless service, it is required to keep track of the signal strength of devices in a mobile ad hoc cloud. The received signal strength indication (RSSI) is a measure to do so, and a threshold RSSI is maintained.

The intermediate mobile devices help the client to obtain services from other devices. When the intermediate devices find that the signal strength has fallen below the threshold, it breaks the service and passes it to a nearby device with a similar configuration. If such a device is not found, the interim result is passed to the client for further action. Figure 5.24 shows when to avail service from the cloud or from a peer device. This threshold policy is executed on the client device that requests for service [30].
