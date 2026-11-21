
![](img/d3b5170e189cada47beca3ef7379bd74_31_0.png)

FIGURE 1.2 Architecture of MANET.

sensor node, and one is the base station. Each of these nodes behaves like a router and routes messages among the connected devices. The architecture is not static and may change with the movement of the nodes. Thus, it can be said that the MANET is a self-organizing network [1].

### 1.2.3 Architecture of Mobile Wireless Sensor Network

Mobile wireless sensor network (MWSN) is a MANET composed of sensor nodes having computational as well as communicational abilities [1]. MWSNs are flexible compared to static sensor networks as they efficiently deal with topological changes. The architecture of the MWSN is depicted in Figure 1.3.

The architecture of a MWSN consists of sensor nodes acting as routers to route information between the nodes. The nodes communicate in an ad hoc manner with other MANETs as well as cellular networks. The benefit of using mobile sensors is the expansion in the

![](img/d3b5170e189cada47beca3ef7379bd74_31_1.png)

FIGURE 1.3 Architecture of mobile wireless sensor network.

number of applications, which would not be possible with static WSNs. Sensors can be employed for health monitoring such as heart rate, blood pressure, and so on [1]. Sensors can be used to track animal movements to get information related to their migration behavior, food habits, and many other purposes.

## 1.3 Generations of Mobile Communication

Budding technologies such as fourth generation (4G) and fifth generation (5G) attract a huge portion of engineering and commerce. However, second-generation (2G) and third-generation (3G) networks remain highly important and support nearly 80% of the mobile phone industry [1]. With the passage of time and improvements in technologies, mobile communication and computing have evolved from first generation (1G) to fifth generation (5G). The first generation of mobile communication was capable of providing only voice services. In addition to this capability, the second generation of mobile communication was capable of providing data services as well. The third generation provided multimedia services in addition to the services provided by the second generation. The fourth generation of mobile communications supported 3D audio and video in addition to the features supported by the third generation. The fifth generation of mobile communications will support complete multimedia using cloud-based offloading. In this section, we present an analysis of the evolving generations of mobile communications and computing.

### 1.3.1 1G Mobile Communication

Developed during 1970–1980, the first generation of mobile communications comprised the analog radio systems [1–5]. These systems function with the employment of frequency division multiple accesses (FDMA), which indicates that every channel makes use of a frequency band for voice calls [2–4]. The 1G mobile system has a small traffic capacity [3], and has a speed of 2.4 kbps [6]. The examples of the 1G mobile system include advance mobile phone service (AMPS), a total access communication system (TACS), Nordic mobile telephony (NMT), Japanese TACS (JTACS), and the C-system [4]. The features of these systems are presented in Table 1.1 [3].

TABLE 1.1 Features of 1G Mobile Communication Systems

| System | Range of Frequency (MHz) | Channel Spacing (kHz) | Number of Channels |
|---|---|---|---|
| AMPS | 824–949 | 30 | 832 |
| NMT-450 | 453–457.5 | 25 | 180 |
| NMT-900 | 890–915 | 12.5 | 1999 |
| TACS | 935–960 | 25 | 1000 |
| JTACS | 915–925 | 25 | 400 |
| C-450 | 460–465.74 | 12.5 | 573 |

The major disadvantages of these systems include the following [4]:

- Low data rate
- Vulnerability to security attacks
- Unavailable roaming facilities

This generation continued to dominate the field of mobile communications until it was replaced by 2G digital cell phones.

### 1.3.2 2G Mobile Communication

Second generation mobile devices were introduced in 1990 [1]. 2G mobile communications makes use of digital modulation and provides voice and limited data services. Global system for mobile communications (GSM) forms the basis of 2G mobile communication. GSM provides roaming and short message service (SMS) facility [4]. GSM was developed to provide a mobile telephone standard, but it was readily honored and accepted universally [3]. GSM standards operate in the frequency ranges of three bands: 900, 1800, and 1900 MHz [2]. The 900 and 1800 MHz bands make use of the same base band signals but operate using different carrier frequencies. The separation of radio frequency between the uplink and downlink carrier for 900 MHz is 45 MHz while that of 1800 MHz is 90 MHz [5]. The 1900 MHz band is used primarily in North America. The frequency separation between the uplink and downlink frequencies is 80 MHz. The GSM features are as follows [3]:

- Adjacent carrier frequencies are separated by 200 kHz.
- GSM uses Gaussian minimum shift keying modulation.
- The transmission rate is 270 kbps.

The GSM architecture consists of the following components [1–3]:

- Mobile station (MS)
- Base station subsystem (BSS)
  - Base transceiver station (BTS)
  - Base station controller (BSC)
- Network switching subsystem (NSS)
  - Mobile services switching center (MSC)
  - Gateway mobile services switching center (GMSC)
  - Home location register (HLR)
  - Visitor location register (VLR)
- Operating subsystem
  - Operation and maintenance center (OMC)
  - Authentication center (AuC)
  - Equipment identity register (EIR)

![](img/d3b5170e189cada47beca3ef7379bd74_34_0.png)

FIGURE 1.4 GSM architecture.

The architecture is pictorially depicted in Figure 1.4. The interface $U_m$ connects the mobile station with the BTS. The BTS is connected with the BSC via the $A_{bis}$ interface. The BSC in turn connects with the MSC via the $A$ interface.

TABLE 1.2 Functioning of Components of GSM Architecture

| Component | Functioning |
|---|---|
| Mobile station | This represents the mobile device and consists of the subscriber identity module (SIM). The international mobile equipment identity (IMEI) uniquely identifies the mobile device. The SIM holds a secret key that helps in authentication and security measures. |
| Base station subsystem | This unit is composed of BTS and BSC. BTS represents the transceivers and antennas used in the cells. BSC administers radio resources for the BTSs [1]. It handles channel setup, frequency hopping, and handover procedures when the users are moving [2]. |
| Network switching subsystem | This unit consists of MSC, GMSC, HLR, and VLR [1–3]. The functioning of each of these parts is as follows [4]:<br>• MSC manages processing of signals, setting up and termination of calls, monitoring calls made to and from a mobile device, call charging, call forwarding, and so on.<br>• HLR maintains databases of MSs in a GSM network. It is responsible for storing subscriber data such as a mobile subscriber ISDN (integrated services digital network) number, and details of subscription parameters such as subscribed services, roaming restrictions, and user’s current VLR status.<br>• VLR is a database that stores both temporary and permanent subscriber data, which are required for communication between MSs in the coverage area of MSC associated with the HLR.<br>• GMSC handles connections to fixed networks such as PSTN (public switched telephone network) or ISDN. |
| Operating subsystem | This unit consists of OMC, AuC, and EIR [1–4]. The functioning of these parts are as follows:<br>• OMC is accountable for controlling the functioning of the component units of GSM architecture.<br>• AuC is used by the HLR to authenticate the users.<br>• EIR is responsible for maintaining a list of all mobile numbers that distinguishes the devices stolen, currently in use, and nonfunctioning devices based on the IMEI number. |
