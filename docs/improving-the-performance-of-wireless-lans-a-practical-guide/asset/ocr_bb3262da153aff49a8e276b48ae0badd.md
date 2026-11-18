![](bbox=[0.08, 0.06, 0.92, 0.25])

FIGURE 2.8 DCF RTS-CTS method (four-way handshaking). (From J. F. Kurose and K. W. Ross, Computer Networking: A Top-Down Approach, 4th ed., New York: Addison Wesley, 2008.)

of a parameter known as the backoff counter. The backoff time is used to initialize the backoff counter. This counter is decreased only when the medium is idle and is frozen when activity is sensed. The backoff counter is periodically decremented by one slot time each time the medium sensed is idle for a period longer than one DIFS. A station transmits a packet when its backoff counter reaches zero. The random backoff time can be computed as follows [39, 46]:

```
Backoff time (BT) = Random () x aSlotTime (2.1)
```

where Random () is an integer randomly chosen from a uniform distribution over the interval [0, CW - 1], where CW is the contention window size. aSlotTime (default value is 20 µs in 802.11) is set equal to the time needed by a station to detect the packet transmission from any other stations.

At the first transmission attempt CW is set to CW_min (minimum contention window size), and it is doubled (2^x x CW_min where m is the maximum retransmission count for a given packet) at each retransmission up to the maximum value of CW_max. After a successful transmission, the contention window is reset to CW_min. In the 802.11 DSSS specification, CW_min = 31 and CW_max = 1,023. A detailed description of the backoff algorithm can be found in [38, 39, 68].

The RTS-CTS mechanism is optional in DCF and is used to mitigate long data packet collisions. Before transmitting a data packet, a station transmits a short RTS packet, and the destination station replies to it after a time period equal to the short interframe space (SIFS) with a CTS packet. The transmitting station is allowed to transmit its actual data packet only