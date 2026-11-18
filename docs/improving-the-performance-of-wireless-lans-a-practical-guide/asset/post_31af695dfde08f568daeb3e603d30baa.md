
### CSMA/CD
Carrier sense multiple access with collision detection. This is a popular access method used by Ethernet LAN based on carrier sensing. Under this scheme, a computer senses the channel and transmits data if the channel is found to be idle (i.e., free). If the channel is busy, the station continues to sense (i.e., listen to) the channel until the channel is idle, and then transmits immediately. If a collision is detected during transmission, the station ceases transmission immediately. After a collision, a station waits a randomly determined amount of time, and then attempts to transmit again.

### Cycle accurate
A simulator that models the operation of a processor on a cycle-by-cycle basis so that the state of the processor at the end of each cycle is correct.

### Data link layer
This is the second layer of the OSI model, and it defines the pattern or purpose of the bits of a frame. Except for the physical layer, which defines the electronics behind a computer interface, it is the lowest level of the OSI model.

### Datagram
A datagram is a block of data meant to be treated as a unit. If the datagram is too large to be handled by a network, it is possible to fragment it for transmission into smaller packets.

### DHCP
Dynamic Host Configuration Protocol. Used to issue and obtain IP addresses, on both local area networks and wide area networks.

### Direct sequence spread spectrum (DSSS)
A transmission technique used to avoid interference and achieve a higher throughput. Instead of a single carrier frequency, a sender and receiver agree to use a set of frequencies concurrently. The practical application of DSSS is in wireless LAN.

### Dynamic loading
The ability of a system to load additional software components (e.g., Java classes) as it executes.

### Dynamic routing
A form of routing in which the routes that packets take in a network are able to change as a function of time. The routes can change as a result of node or link failures, or as a result of node or link characteristics (speed, cost, etc.), including the volume of traffic that is currently being serviced.

### Ethereal
An open-source implementation of a packet sniffer. Available freely at http://www.ethereal.com.

### Ethernet
A popular LAN technology that uses a shared channel and the CSMA/CD access method. Basic Ethernet operates at 10 Mbps, Fast Ethernet operates at 100 Mbps, and Gigabit Ethernet operates at 1,000 Mbps.

### Extended service set (ESS)
In a large-scale, campus-wide WLAN, a wired backbone network would connect several BSSs via APs to form a single network, and thereby extend the wireless coverage area. Such a single network is called an extended service set (ESS) and has its own identifier, the ESSID, which is the name of that network and is used to distinguish it from different networks.

### Firewalls
A software application running on a device that is responsible for filtering incoming and outgoing traffic.

### Frame
The formatted packet that the underlying hardware accepts and delivers.

### Frequency hopping spread spectrum (FHSS)
A technology normally used in wireless LANs. FHSS operates by transmitting short bursts of data on different frequencies. One burst is transmitted on one frequency, a second burst is transmitted on a second and different frequency, and so forth.

### Gbps
Gigabits per second. It is a unit of data transfer equal to 1,000 Mbps or 10^9 bps.

### GUI
Graphical user interface. Most of the modern operating systems provide a GUI, which enables a user to use a pointing device, such as a computer mouse, to provide the computer with information about the user's intentions.

### Hub
A networking device that interconnects two or more workstations in a star-wired local area network and broadcasts incoming data onto all outgoing connections. To avoid signal collision, only one user can transmit data through the hub at a time.

### IBSS
Independent basic service set. A wireless LAN configuration without access points. IBSS is also referred to as ad hoc mode wireless network.

### IEEE
Institute of Electrical and Electronic Engineers. It is one of the largest professional nonprofit organizations in the world. IEEE defines network standards (e.g., IEEE 802.11).

### IEEE 802.11ac/ad
The 802.11ac is the next-generation Wi-Fi technology; it is a major enhancement to 802.11n to achieve a high data rate by using wider RF bandwidth, more MIMO spatial streams, and high-density modulation. IEEE 802.11ad is a new standard for very high throughput multigigabit Wi-Fi operating in the 60 GHz band. This is suitable for short-range communications such as HD video streaming between devices in the same room.

### IEEE 802.11b/g/e/n
Generally refers to WLAN standards. The IEEE 802.11b is the wireless LAN standard with a maximum bandwidth of 11 Mbps operating in the 2.4-GHz band. The 802.11a standard is the high-speed WLAN with a maximum bandwidth of 54 Mbps operating in the 5-GHz band. The 802.11g standard is backward compatible with 802.11b with a maximum bandwidth of 54 Mbps operating in the 2.4-GHz band. IEEE 802.11e is a standard for quality of service in 802.11 WLANs. IEEE 802.11n is an 802.11 WLAN security standard. IEEE 802.11n is a high-speed WLAN standard that uses MIMO. It supports both 2.4 and 5 GHz and is backward compatible with 802.11b/g and 802.11a.

### Infrared
Electromagnetic waves whose frequency range is above that of microwave but below the visible spectrum. The applications of infrared technology include TV remote control and WLAN systems.

### Infrastructure network
A class of wireless network architecture in which mobile stations communicate with each other via access points, which are usually linked to a wired backbone. Such a network has a fixed infrastructure and a centralized control.

### IP address
A 32-bit-long address assigned to hosts using TCP/IP. In dotted decimal format the address is written as four octets separated with periods that are made up of a network ID section, an optional subnet ID section, and a host ID section.

### LAN
Local area network. A class of computer networks covering a relatively small geographic area, e.g., a room, a building, or a campus. A LAN is owned by a single organization and physically located within the organization's premises. Ethernet is the most popular LAN architecture.

### Local loop
A term that telephone companies use to refer to the wiring between the central office and a subscriber (e.g., an individual business or residence). A variety of technologies have been developed to provide high-speed digital services over existing local loop wiring.

### Logical topology
The way data are sent internally from one computer (or device) to another connected computer or device.

### MAC address
Also known as physical address. Each MAC address is a 48-bit binary address normally written in hexadecimal notation. If the unique MAC address that exists on the NIC of the receiving computer is identical to the destination MAC address defined in a packet, the computer will attempt to receive the packet and process the data. All other computers on the network that have different physical addresses will not attempt to accept the packet for processing.

### MAN
Metropolitan area network. A MAN is a backbone network that links multiple LANs in a large city or a metropolitan region.

### Medium access control protocol
See channel access protocol.

### Mesh topology
A network architecture in which a node has a point-to-point connection to other nodes. Since every node has a dedicated point-to-point link to every other device, mesh topology offers the highest throughput (i.e., faster speed) as well as better fault tolerance than any other topology. Mesh topologies are not very popular for LANs because they are very expensive and difficult to change. For example, to connect n devices on a network, you will need n(n – 1)/2 connections and (n – 1) ports per device. Thus, for a network of 10 workstations, there will be 45 physical links (interfaces) between them.

### MHz
Megahertz—a measure of frequency equivalent to 1 million cycles per second.

### Network interface card (NIC)
A hardware device (i.e., card) that plugs into a workstation, file server, printer, or other device to connect it to a network and communicate with other network nodes. A NIC can be thought of as both a transmitter and a receiver (i.e., it is a transceiver).

### Network layer
This is the third layer of the OSI model, and it defines the means for host-to-host logical addressing across a network. In the OSI model, it is immediately above the data link layer.

### Network simulator
A computer program that simulates the layout and behavior of a network and enables network activity to be initiated and observed.

### Network traffic
The network traffic denotes the number, size, and frequency of packets transmitted across a network at a given amount of time.
