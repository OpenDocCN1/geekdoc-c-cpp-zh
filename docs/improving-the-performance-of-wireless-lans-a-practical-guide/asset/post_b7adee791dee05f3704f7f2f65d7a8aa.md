
## WLAN STANDARDS

The Institute of Electrical and Electronic Engineers (IEEE) released the 802.11 standard for WLAN in 1997. The specification requires a data transfer rate of 1 and 2 Mbps while retaining compatibility with existing LAN hardware and software infrastructure. The standard defines protocols for the medium access control (MAC) layer and physical transmission in the unlicensed 2.4-GHz radio band. After successful implementation by commercial companies such as Lucent Technologies, an amendment was made for better performance in the same year. The resulting standard was IEEE 802.11b, which specifies higher data transfer rates of 5.5 and 11 Mbps.

The 802.11b standard differs from the 802.11 in the MAC layer even though it retains compatibility with its predecessor. The physical layer (PHY) is left unchanged. The 802.11b standard was approved in 1999, and during that year the term wireless fidelity, or Wi-Fi, was introduced. The 802.11b has proven to be very successful in the commercial domain, and the majority of Wi-Fi devices still support the 802.11b standard.

In parallel with 802.11b, another variant of the original 802.11 was also made. This variant is referred to as 802.11a, which differs from both 802.11 and 802.11b by using the 5-GHz band rather than 2.4-GHz band. The 5-GHz radio band is unlicensed in the United States, but not in many other countries, especially in Europe. The 802.11a standard provides up to 54 Mbps, which is much faster than both 802.11 and 802.11b. However, the use of different radio frequencies denies compatibility between 802.11a and 802.11/802.11b. Nevertheless, 802.11a was found satisfactory and approved in 1999.

To resolve the incompatibility problem between the standards, an amendment to 802.11a was approved in 2003. The new standard is referred to as 802.11g, which operates in the 2.4-GHz radio band while retaining the 54-Mbps data transfer rate of 802.11a. There are other standards in the 802.11 family, such as 802.11n, 802.11u, and 802.11ad (discussed in Chapter 16), as summarized in Table 1.1.

## MOTIVATION FOR WLAN PERFORMANCE STUDY

Despite these potential benefits of WLANs, one of the challenges faced by engineers and designers of WLANs is to increase throughput per user of a typical WLAN with a medium to large number of users. The quality of service (QoS) requirement for WLAN applications involves one or more

| Standard | Description | Status |
| :--- | :--- | :--- |
| 802.11 | WLAN; up to 2 Mbps; 2.4 GHz | Approved June 1997 |
| 802.11a | WLAN; up to 54 Mbps; 5 GHz | Approved September 1999 |
| 802.11b | WLAN; up to 11 Mbps; 2.4 GHz | Approved September 1999 |
| 802.11g | WLAN; up to 54 Mbps; 2.4 GHz | Approved June 2003 |
| 802.11f | Inter-AP Protocol (IAPP) | Approved 2003 |
| 802.11h | Use of the 5-GHz band in Europe | Approved 2003 |
| 802.11i | New encryption standards | Approved November 2004 |
| 802.11e | New coordination functions for QoS | Approved November 2005 |
| 802.11n | MIMO physical layer | Approved October 2009 |
| 802.11u | Emergency QoS | Approved February 2011 |
| 802.11ad | Very high throughput Wi-Fi | Approved December 2012 |
| 802.11ac | Next-generation WLAN draft | Drafted in December 2012; final in 2014 |

Source: IEEE 802.11-2007, IEEE Standard for Information Technology—Telecommunications and Information Exchange between Systems—Local and Metropolitan Area Networks—Specific Requirements—Part 11: Wireless Medium Access Control (MAC) and Physical Layer (PHY) Specifications (revision of IEEE 802.11-1999), New York: IEEE, 2007.

aspects, such as throughput, packet delay, and packet drop ratio and fairness (i.e., equality in channel access). Another challenge is to provide a QoS to all active stations on the network in the presence of noise or interfering signals.

Table 1.2 shows that the throughput of 802.11 WLANs operating under normal channel conditions deteriorate significantly as traffic loads increase [20, 21]. To maximize the performance promised by these technologies, the key performance-limiting factors need to be identified and quantified and careful system design and deployment are necessary.

To achieve these objectives, the key performance-limiting factors of WLANs, such as MAC protocols, radio propagation environments, routing protocols, and the traffic type and their arrival distributions, have been quantified. A new wireless MAC protocol was developed as an extension to the original 802.11 that not only eliminates the possibility of “wasting” bandwidth in the backoff state, but also significantly improves system performance. The effect of radio propagation environments on WLAN performance was examined through various propagation measurement scenarios in an obstructed office block, computer laboratory, and a suburban residential house. By integrating radio propagation modeling (i.e., the PHY) and a MAC protocol, a robust cross-layer

| Technology | Maximum Data Rate (Mbps) | Operating Conditions | Low Traffic (2 active users) | Medium Traffic (5 active users) | High Traffic (10 active users) |
|---|---|---|---|---|---|
| 802.11a (OFDM) | 54 | Perfect | 17 Mbps | 7 Mbps | 3 Mbps |
| | | Normal | 11 Mbps | 5 Mbps | 2 Mbps |
| 802.11b (DSSS) | 11 | Perfect | 5 Mbps | 2 Mbps | 1 Mbps |
| | | Normal | 3 Mbps | 1 Mbps | 500 kbps |
| 802.11g (CCK, OFDM) | 54 | Perfect | 17 Mbps | 7 Mbps | 3 Mbps |
| | | Normal | 11 Mbps | 5 Mbps | 2 Mbps |

Source: J. Fitzgerald and A. Dennis, Business Data Communications and Networking, 10th ed., New York: John Wiley & Sons, 2009.

design framework that offers better delay-throughput performance was developed. The effect of access point (AP) configuration and placement was examined by propagation measurements. The impact of routing protocols on the performance of a typical 802.11 network has been investigated by extensive simulation. The effect of packet arrival distributions and transport protocols on system performance has been explored by simulation studies. The combined effect of signal strength and traffic type on WLAN performance has been analyzed. By comparing system performances, the effectiveness of the key performance-limiting factors on WLAN performance was also investigated.

## METHODOLOGY ADOPTED FOR WLAN PERFORMANCE STUDY

A main objective of this book is to identify and measure the key factors influencing WLAN performance. To achieve this objective, computer simulations and radio propagation measurements in real environments have been used to estimate system performance. Real hardware to measure WLAN performance and generalization of the research findings by simulation have been used in preference to the complex theoretical modeling of indoor radio propagation and system implementation. However, analytical modeling (i.e., mathematical approach) is only an approximation and always produces discrepancies with real systems. It is therefore essential to verify the results of such analytical models with either propagation measurements in a real environment or by computer simulation [22-24].

![](img/05f64174de24f24a990b134b347a6569_55_0.png)

FIGURE 1.1 Block diagram of the adopted methodology.

Figure 1.1 outlines the methodology adopted in this book. A measurement-based performance estimation approach was used to quantify the influence of the propagation environment on system performance (Chapter 7), performance of 802.11g in an obstructed office space (Chapter 8), the effect of an AP configuration and placement on WLAN performance (Chapter 10), and the combined effect of signal strength and traffic type on WLAN performance (Chapter 14). This measurement-based methodology has also been employed by many leading network researchers for propagation studies (25–29) and real-time traffic characterization [30–33]. The advantage of this measurement approach is that the influence of radio propagation is included implicitly, and therefore it provides an unbiased representation of the environment and facilitates trustworthy performance estimation.

Both the network simulator 2 (ns-2) [33] and OPNET Modeler [34], object-oriented discrete-event network simulation packages, were used extensively as primary tools for the performance study of 802.11 WLANs, including the performance evaluation of a new wireless MAC protocol (Chapter 9), the effect of routing protocols (Chapter 11), cross-layer WLAN design optimization (Chapter 12), and to quantify the impact of traffic arrival distribution on WLAN performance (Chapter 13). Simulations
