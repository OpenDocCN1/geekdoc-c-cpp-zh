![](bbox=[0.15, 0.08, 0.85, 0.45])

Fig. 6 Improved Internet Connection with Two WiFi Hotspots through Cellular network

# 3.2 Hybrid Wired RS485 and Wireless Sensor Networking Approach

To improve the local sensor and communication reliability that may be caused by bad weather and other unexpected accidents at the RIA bridge, additional add-on wireless DAQ modules would be necessary. In addition to the corrosion data collected via RS485-based sensors, it may allow redundant corrosion data from these wireless DAQ modules. Typical data size from each sensor node per day would be less than one kilo bytes. Therefore, a low data rate, low frequency, data communication channel would be sufficient to meet the need.

The ZigBee is a communication protocol specification for low-power, low-data rate (up to 250 kbps. The network layer below ZigBee is the IEEE 802.15.4 standard that defines power management, addressing, error correction, message formats, etc. It is best suited for such applications as sensors, interactive toys, smart badges, remote controls and home automation [22]. We adopted ZigBee technology and successfully designed and tested a Zigbee based wireless sensor network, which includes six sensor nodes using Adruino Uno (12-bit ADC) and Xbee radio module; and the mesh network with one coordinator node, router nodes, and end device nodes

Fig. 7 shows the exact location for the sensors 1 to 6 with both wired RS-485 DAQs and wireless ZigBee with Arduino-based DAQs. The green lines indicate the physical RS-485 cable connection and the yellow dashes show the possible data routes. However, based on the sensor’s location, not all the sensor nodes can reach the receiver/coordinator directly. If we assume that 1 routing unit (RU) is equal to 100 feet with no