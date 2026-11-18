
![](img/207b1156b3e1975e9436d1783250becc_1415_0.png)

## Fig. 5. CPU Utilization Measurement for the Notification Service

Firstly, the experiment is defined by 100 concurrency level and 100 requests in 1 second for the beginning state. As shown in Fig. 5, we then increase the number of requests to 700 respectively for each evaluation step. The results show that the test environment can only accept around 700 concurrent requests, and the CPU utilization reaches the upper bound performance.

On the other hand, we also evaluate the number of connections established by Server-Sent Event for pushing data between server and client browsers. The results show that when 700 concurrent connections are established, the CPU utilization is around 60%. It means that the proposed notification server performs better than the commonly used HTTP server. Finally, we also tested how many push criteria can be received concurrently from user browsers to the server side. As shown in Fig. 5, when receiving 700 concurrent criteria, the CPU utilization is still around 60%. It means that its overhead is almost zero for the criteria reception in our proposed notification service implementation.

![](img/207b1156b3e1975e9436d1783250becc_1415_1.png)

## Fig. 6. Memory Utilization Measurement of the Notification Service

We also evaluated the memory utilization for the implementation of notification service. Fig. 6 describes that it almost consumes no memory for the common HTTP request no matter how many concurrent requests are received from the client sides. The test results show that the Server-Sent Event costs much more memory than common HTTP implementation. It almost reaches the upper bound of memory utilization when the concurrent request number is 500 or more. On the other hand, we can see that the number of criteria consumes almost the same memory size as the Server-Sent Event. This can be much improved in the future.

![](img/207b1156b3e1975e9436d1783250becc_1416_0.png)

## Fig. 7. Stability of the Notification Service

Finally, we evaluate the reliability of our proposed notification service. Each test request in the experiment includes three properties, connection, length and exception. As shown in Fig. 7, the failure rates of concurrent requests are less than 5%. Generally speaking, the results are not acceptable for a requirement of a reliable service. But for the case of a dynamic web service, it was reasonable because all failure requests belong to length property in the experiment. It is because that content-type of html varies for each response. This will result in the performance illustrated in Fig. 7, and it is reasonable.

## References

- 1. Polling, http://en.wikipedia.org/wiki/Polling_(computer_science)
- 2. Long polling, http://en.wikipedia.org/wiki/Push_technology
- 3. pubsubhubbub, https://code.google.com/p/pubsubhubbub/
- 4. WebSocket, http://en.wikipedia.org/wiki/WebSocket
- 5. Server-Sent Event, http://www.html5rocks.com/en/tutorials/eventsource/basics/
- 6. J. P. Martin-Flatin: Push vs. Pull in Web-based Network Management. In: Proceedings of the Sixth IFIP/IEEE International Symposium on Integrated Network Management, pp. 3-18, (1999)
- 7. A. L. de Oliveira Cavalcanti, A. J. de Souza, D. Silva, G. Rocha and F. S. de L. Filho.: Integrating mobile devices and industrial automation through web services. International Conference on Industrial Informatics, pp. 173-176, (2009)
- 8. S. Sebastine, K. Kyoung-Don, T. F. Abdelzaher and S. H. Son.: A scalable web-based real-time information distribution system for industrial application. Annual Conference of the IEEE on Industrial Electronics Society, Vol. 3, pp. 1810-1815, (2011)
- 9. N. Miyao, Y. Iwaki, T. Yamazaki and N. Kuji.: Hybrid processing system for sensor networks based on an event-driven framework. The Institution of Engineering and Technology, Vol. 4, No. 7, pp. 776-785, (2011)
- 10. C. Pautasso and E. Wilde.: Push-Enabling RESTful Business Processes. International Conference on Service-Oriented Computing, Vol. 7084, pp. 32-46, (2011)

## An Environmental Monitoring System for Air Quality Control*

Chao-Tung Yang**, Jung-Chun Liu, Yun-Ting Wang, Chia-Cheng Wu, and Fang-Yie Leu
Department of Computer Science, Tunghai University, Taichung City, 40704 Taiwan R.O.C.
ctyang@thu.edu.tw; jcliu@thu.edu.tw; winnie5356@gmail.com; js790427@gmail.com; leufy@thu.edu.tw

### Abstract

The progress of medical and the promotion of medicine and health, the concept of preventive healthcare is widespread. People begin to concern about the quality of the environment where they stayed. The environmental comfort index include temperature, relative humidity, illumination, noise and carbon dioxide. In this paper, we build an environment quality monitoring system, which can adjust the air quality indoor and monitor the concentration of harmful gases. The system will alert if the content of harmful gases exceeds the standard. We hope that based on these real-time data, the proposed system can help people make right and timely decisions, and act on time to maintain a beneficial environment in the monitored area.

### Keywords

Preventive healthcare; Environmental comfort index; Environment monitoring; Harmful gases

## 1 Introduction

With medical advances, aging is inevitable, aging in place has become a hot topic now, but the safety and care of the elderly at home has become a topic. When the young people go to work, at home, only retired parents with preschool children, elderly parents will inevitably worry about whether forgot to turn off the gas, gas will close the newly renovated door leading to high concentrations of formaldehyde causing harm to the body, the necessity of these conditions is illustrated indoor harmful gas monitoring.

In the meanwhile, we have constructed an information platform to provide necessary features, such as electronic health records storage and air monitoring, and archived data collected by our devices in a safe and standard format.

* This work is sponsored by Tunghai University the U-Care ICT Integration Platform for the Elderly, No.103GREEEnS004-2, Aug. 2014. This work was supported in part by the Ministry of Science and Technology, Taiwan ROC, under grant numbers 101-2632-H-092-002-MY3 and 103-2221-E-029-021.
** corresponding author

Through real-time monitoring system, the administrators can learn the air quality in the whole area, and notify department members by communications systems to decrease the infection rate. On the other side, the platform also has machine learning ability, provided with data collected and analyzed by field detection of medical facilities. Besides monitoring functions, the proposed platform can be used to prevent outburst of major diseases.

## 2 Background and Related Work

### 2.1 Internet of Things (IOT)

Internet of Things (IOT) means a great integration including ubiquitous devices and facilities, such as built-in intelligence like sensor, mobile terminal, industrial system, floor control system, home intelligent facilities and monitoring system, or enabled device like every kind of assets on RFID label, object capable with wireless terminal, mote etc. With Web 4.0, IOT reached M2M, Grand Integration/MAI and cloud computing-based SAAS. In Intranet, Extranet or Internet form, IOT uses appropriate information security system, providing safe, guided and even individualized real time monitoring, capable to achieve everything high efficiency, high saving energy, high security and environmental protection in an integrated service. IOT and its related Taas service compose the major structure of Web 4.0 based on Web 3.0.

### 2.2 ZigBee

ZigBee is a specification for a suite of high level communication protocols using small, low-power digital radios based on an IEEE 802.15.4 standard for personal area networks. ZigBee devices are often used in mesh network form to transmit data over longer distances, passing data through intermediate devices to reach more distant ones. This allows ZigBee networks to be formed ad-hoc, with no centralized control or high-power transmitter/receiver able to reach all of the devices. Any ZigBee device can be tasked with running the network.

ZigBee is targeted at applications that require a low data rate, long battery life, and secure networking. ZigBee has a defined rate of 250 kbit/s, best suited for periodic or intermittent data or a single signal transmission from a sensor or input device. Applications include wireless light switches, electrical meters with in-home-displays, traffic management systems, and other consumer and industrial equipment that requires short-range wireless transfer of data at relatively low rates. The technology defined by the ZigBee specification is intended to be simpler and less expensive than other WPANs, such as Bluetooth or Wi-Fi.

ZigBee protocol layers from bottom to top are the physical layer (PHY) and media access (MAC) layer, network layer (NWK), application layer (APL). The role of the network devices can be divided into ZigBee Coordinator, ZigBee Router, and ZigBee End devices. Figure 1 shows a ZigBee Coordinator used in the experiment.
