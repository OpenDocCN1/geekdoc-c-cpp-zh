

a system. Kerberos allow users to be authenticated without their passwords being exposed over the network [13]. They allow mobile users to authenticate to foreign networks where they are unknown [15]. However, security provided by Kerberos is also limited and is susceptible to offline attacks [13–15].

## 1.6.2 Mobility

Mobile devices are able to change locations unlike static devices. The risk of information loss increases with mobility. The challenges associated with mobility are discussed in the following sections.

### 1.6.2.1 Changing Network Address

As their location changes, mobile devices use different access points and different addresses. When in active mode, devices cannot be moved to a new address [13]. The address for a host name is cached in the system memory for a long time without the provision of validating the data stored. In the IP, for example, a host name is embedded with its network address. Thus, changing the location means acquiring a new IP name. Some methods for solving address migration are as follows [13]:

- Broadcasting: The broadcast method facilitates a message to be sent to all mobile hosts in the network asking for their current address. But this method is cost-inefficient owing to the increase in the number of messages being sent over the network [13]. To solve this problem, selective broadcast can be advantageous, where broadcast messages are sent only to the hosts that know the sending device previously. Thus with selective broadcasting, the number of messages being sent over the network is reduced.

- Central service: The central service method facilitates the current address of each mobile device in the network to be maintained in a centralized database [13]. The information in the database is periodically updated. Although centralized, this method is advantageous with the usage of database replication, which reduces the possibility of loss of information.

### 1.6.2.2 Locality Migration

Mobile communication prompts the locations to migrate as the user moves; for example, if the mobile device finds the nearest server over time, there is no restriction that this server will continue to be nearest to the mobile device. Thus, additional cost, power, and time are required to select a new server each time the device moves. In order to eliminate this disadvantage, the service connections may be dynamically moved to servers that are closer to the device [13].

### 1.6.2.3 Location Management

Location management is an important area of mobile communication [17–20]. In a personal communication services (PCS) network, the service area is divided into a number of location areas. The process of tracking the location of a mobile terminal (MT) is referred to as location management. Basic operations involved in location management are location update and paging. Whenever a mobile terminal enters a location area, a location update is performed. On arrival of an incoming call, the network searches the called MT; this process of searching the called MT is referred to as paging [21–23].

### 1.6.2.4 Mobile Network Traffic Forecasting

Network traffic forecasting is a significant component of early network deployment and dynamic optimization of network capacity. Advanced network traffic forecasting can lessen the initial network investment costs by better approximation summation and intracell network demand. Short-term traffic prediction results in more optimal beam forms within a cell and better allocation of both intracell and intercell network capacity. Long-term network traffic forecasting is critical for the optimal deployment of network equipment throughout a mobile operator’s coverage area. Short-term network traffic forecasting helps the operators to dynamically optimize capacity within a cell and among cells [21,23–25].

### 1.6.2.5 Mobile Call Admission Control and Handover Management

A base station blocks new calls and call handoffs during peak times when its reserve capacity, called the guard channel, for new calls and call handoffs is completely filled [24]. By utilizing spare capacity, a cell could accommodate new requests without negatively affecting the service levels of existing requests. With the growth in other types of call classes, or applications, such as e-mail and file downloads, which are less sensitive to latency, a mobile operator might be able to shift capacity from one call class to another without significantly affecting the users’ experience levels during peak times [25]. Future hardware and software advancements could enable channel borrowing between neighboring base stations, thereby increasing a mobile network’s overall utilization. Efficient handoff management prevents call dropping and avoids unwanted interruption of service. By dynamically adjusting the call admission thresholds for new calls and call handoffs, a base station can better utilize its available capacity and potentially increase revenues during peak periods [25,26].

## 1.6.3 Resource Limitation

Mobile devices are resource-constrained in terms of storage capacity and battery lifetime. These constraints are discussed in the following subsections.

### 1.6.3.1 Data Storage

The memory of mobile devices is finite. Thus, these devices are not capable of storing an unlimited volume of information. This is a major constraint of the mobile devices because, with the increasing usage of mobile devices, the need to store various data in the device memory also increases. Solutions proposed for handling this shortcoming includes offloading the storage to some other device as facilitated by cloud computing, or, more specifically, mobile cloud computing [26].

### 1.6.3.2 Power Consumption

In the absence of any power outlet or portable generator, mobile devices rely on battery power for functioning [13]. Battery is one of the main alarms for mobile devices. Quite a few solutions have been proposed to enhance the CPU performance and to manage the disk and screen in an efficient manner to reduce power consumption [15]. However, these solutions require changes in the structure of mobile devices, or they require new hardware, which results in an increase of cost and may not be feasible for all mobile devices [15]. The computation offloading technique is proposed to migrate large computations and complex processing from resource-limited mobile devices to resource-rich cloud servers. This avoids lengthy application executions on mobile devices that consume a large amount of power [26]. On the other hand, base stations in a network consume high power. To reduce the power consumption by base stations, various schemes are proposed by Mukherjee and De [27]. To achieve a low-power congestion control scheme, Hung et al. proposed a traffic-based cellular network deployment method [28].

## 1.6.4 Mobile Channel Model

Modeling of a mobile communications channel is one of the most fundamental areas of mobile technology and is essential for the design, evaluation, and testing of mobile systems. Understanding the channel state is also critical for smart antennas [16,21-24]. Among other benefits, more sophisticated channel models could help mobile operators optimize base station deployment and periodically tune base stations’ transmission patterns, which would allow them to increase the usable capacity those stations [26]. To achieve higher mobile network performance levels, channel models need to more accurately estimate the actual channel conditions for initial network planning and continuously update the channel state to adjust a base station’s beam forms [16,21-27].

## 1.6.5 Disaster Management

Because of the sudden occurrence of a natural disaster or an accident, the number of users in a cell within that devastated area increases rapidly. Therefore, the number of call arrivals and call generations increases suddenly in that confined area.

## 1.6.6 Mobile Data Mining

Highly developed data mining could provide a means for better understanding mobile users, enabling mobile operators and other mobile service providers to provide services tailored to specific customer segments and ultimately to individual users. Such efforts could stimulate greater user spending and increase customer satisfaction, thus decreasing customer defection [29].

## 1.6.7 Quality of Service

New QoS measurement tools will help service providers, such as mobile telephone vendors, to better measure and monitor users’ experience with various applications, including voice calls, SMS, email, web browsing, video clips, streaming video, and GPS. The growth of mobile data applications is expected to hurt the capacity of mobile networks and could degrade the quality of experience during periods of peak demand. Acceptance of new mobile services will depend on the quality perceived by end users; this will require providers to have effective tools and methods to monitor and measure services.

