
![](img/05f64174de24f24a990b134b347a6569_76_0.png)

## FIGURE 2.7 IEEE 802.11 MAC architecture.

deployed because of its simplicity in operation and robustness. This protocol is further considered in Chapter 9 in the performance study of 802.11 WLANs. The DCF and PCF channel access mechanisms are described in the “IEEE 802.11 DCF” and “IEEE 802.11 PCF” sections, respectively.

## IEEE 802.11 DCF

In the DCF, wireless stations communicate on a network using a contention-based channel access method known as CSMA/CA. DCF defines two mechanisms for packet transmission: (1) basic access mode with two-way handshaking (DATA-ACK-DATA ...) and (2) four-way handshaking (RTS-CTS-DATA-ACK-RTS-CTS ...). This section describes the DCF four-way handshaking access method since the basic two-way handshaking mechanism follows the same principle, except the RTS and CTS control packets.

The principle of operation of the DCF four-way handshake is illustrated in Figure 2.8. In the four-way handshaking mechanism, a station monitors the channel until an idle period equal to a DCF interframe space (DIFS) is detected. If the channel is found to be busy, the station defers (and continues listening to the channel) until the channel becomes idle for at least one DIFS. Then the station begins its backoff time to avoid collisions. After a successful backoff time the station transmits a packet. To avoid channel capture, a station must wait a random backoff time between two consecutive new packet transmissions, even if the medium is sensed idle in the DIFS. In the backoff time, the time axis is slotted and a station is allowed to transmit only at the beginning of each time slot. The collision avoidance technique adopted in 802.11 is based on a binary exponential backoff (BEB) scheme, which is implemented in each station by means

![](img/05f64174de24f24a990b134b347a6569_77_0.png)

FIGURE 2.8 DCF RTS-CTS method (four-way handshaking). (From J. F. Kurose and K. W. Ross, Computer Networking: A Top-Down Approach, 4th ed., New York: Addison Wesley, 2008.)

of a parameter known as the backoff counter. The backoff time is used to initialize the backoff counter. This counter is decreased only when the medium is idle and is frozen when activity is sensed. The backoff counter is periodically decremented by one slot time each time the medium sensed is idle for a period longer than one DIFS. A station transmits a packet when its backoff counter reaches zero. The random backoff time can be computed as follows [39, 46]:

```
Backoff time (BT) = Random() × aSlotTime (2.1)
```

where Random() is an integer randomly chosen from a uniform distribution over the interval [0, CW - 1], where CW is the contention window size. aSlotTime (default value is 20 µs in 802.11) is set equal to the time needed by a station to detect the packet transmission from any other stations.

At the first transmission attempt CW is set to CW_min (minimum contention window size), and it is doubled (2^x × CW_min where m is the maximum retransmission count for a given packet) at each retransmission up to the maximum value of CW_max. After a successful transmission, the contention window is reset to CW_min. In the 802.11 DSSS specification, CW_min = 31 and CW_max = 1,023. A detailed description of the backoff algorithm can be found in [38, 39, 68].

The RTS-CTS mechanism is optional in DCF and is used to mitigate long data packet collisions. Before transmitting a data packet, a station transmits a short RTS packet, and the destination station replies to it after a time period equal to the short interframe space (SIFS) with a CTS packet. The transmitting station is allowed to transmit its actual data packet only if the CTS packet is received correctly. Other stations that overhear either an RTS or a CTS, or both, set their network allocation vector (NAV) to the value carried by the duration field (i.e., length of the data frame to be transmitted) of the RTS-CTS packet. The NAV is a value that indicates to a station the remaining time before the wireless medium becomes available. Any other station that hears either RTS or CTS packets can use the data packet length information to update its NAV containing the information of the period for which the channel will remain busy. Thus, any hidden station can defer its transmission suitably to avoid collisions. Since transmitting RTS and CTS packets increases the overhead, there is a trade-off between such overhead and the overhead incurred due to collisions between large-sized packets in the basic access mode. The RTS threshold that determines the appropriate use of the RTS-CTS mechanism is defined in the 802.11 protocol [39]. More details about basic DCF and RTS-CTS can be found in [69, 70]. DCF is further considered in Chapter 9 for performance comparison purposes.

## IEEE 802.11 PCF

Real-time multimedia traffic, such as voice and video, requires bounded end-to-end delay unlike non-real-time data traffic. DCF (described in the “IEEE 802.11 DCF” section) is not suitable for supporting real-time traffic because it does not provide any service differentiation (i.e., all packets are treated equally whether real time or non-real time). To overcome this service differentiation problem, the IEEE 802 committee defined an optional access method, PCF.

PCF is a centralized, polling-based access mechanism that requires the presence of an AP that acts as point coordinator (PC). This PC initiates and controls the contention-free period in which PCF is used. The PC first senses the channel for the PCF interframe space (PIFS) period and then starts a contention-free (CF) period by broadcasting a beacon frame. All stations, upon receiving the beacon, will set a value equal to duration time contained in the duration field of the beacon’s control header within their NAV. The length of the CF period depends on the coordination result from the neighboring PCs; the maximum value is the same as the super-frame. But, if there is more than one PC using the same radio frequency, which may conflict with other PCs, then the length of the CF is smaller than the super-frame. PCF would be especially well suited for real-time traffic for quality of service (QoS); however, PCF is not implemented in current 802.11 products. The 802.11 committee developed a new standard called 802.11e [71, 72], which is an extension of DCF and provides a distributed access mechanism for service differentiation. More details about PCF can be found in the computer networking literature [39, 46, 73–75].

## SHORTCOMINGS OF 802.11

Although 802.11 has been standardized and is gaining widespread popularity as a channel access protocol for WLANs, the protocol several potential limitations. One of the limitations of the 802.11 protocols is the low bandwidth utilization under medium to high traffic loads, and consequently, it achieves low throughput, high packet delay, and a high packet drop ratio. Another deficiency of the 802.11 protocol is poor fairness in sharing a channel bandwidth among the active stations [76]. Another fundamental problem of the 802.11 protocol is high transmission overheads (headers, backoff time, interframe spaces, and acknowledgments) [20, 77, 78]. The proposed buffer unit multiple access (BUMA) protocol described in Chapter 9 overcomes these shortcomings of 802.11. The overhead of DCF is also analyzed in Chapter 9.

## WLAN PERFORMANCE ESTIMATION APPROACHES

The performance of a typical WLAN system can be measured with respect to mean throughput and packet delay. This section describes methods for WLAN performance estimation adopted in this book. Since this book focuses on performance improvement of WLANs, it is necessary to adopt a methodology that is able to quantify the effectiveness of such performance estimation in real systems.

In the estimation of WLAN performance, both propagation measurements and simulations were used. A measurement-based approach was adopted because it inherently includes the interactions between the real hardware and the environment. It also provides an unbiased representation of the radio channel without any assumptions on how signals propagate in the environment. Although this measurement-based approach is time- and labor-intensive, it can be significantly reduced by automating the measurement system and process as highlighted in [25]. While simple statistical propagation models offer quick estimates of how signals propagate in an indoor environment, they do not capture all the variables/parameters of real systems. Similarly, the development of analytical models for the performance evaluation of 802.11 WLANs for station N ≥ 2 is very difficult because of capturing the dynamic behaviors of multiple stations. Therefore, many leading network researchers have used computer

