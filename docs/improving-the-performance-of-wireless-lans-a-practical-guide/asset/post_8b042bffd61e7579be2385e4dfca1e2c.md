

| Technology | Frequency Range | Air Access Scheme | Data Rate (Mbps) |
| :--- | :--- | :--- | :--- |
| 802.11 | 2.4 GHz | FHSS, DSSS, Infrared (Ir) | 1, 2 |
| 802.11a | 5.15–5.25 GHz (50 mW), 5.25–5.35 GHz (250 mW), 5.725 to 5.825 GHz (1W) | OFDM | 6, 9, 12, 18, 24, 36, 48, 54 |
| 802.11b | 2.4–2.4835 GHz | DSSS using CCK | 1, 2, 5.5, 11 |
| 802.11g | 2.4–2.4835 GHz | CCK and OFDM | 6, 9, 12, 18, 24, 36, 48, 54 |
| HyperLAN2 | 5.15–5.35 GHz, 5.470–5.725 GHz | OFDM | 6, 9, 12, 18, 24, 36, 48, 54 |

Source: IEEE, IEEE Standard for Wireless LAN: Medium Access Control (MAC) and Physical Layer (PHY) Specifications; IEEE 802.11 WG, New York: IEEE, 1997; IEEE, Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications: High-Speed Physical Layer Extension in the 2.4 GHz Band, IEEE 802.11b WG, New York: IEEE, 1999; IEEE, Part 11: Wireless LAN Medium Access Control (MAC) and Physical Layer (PHY) Specifications: High-Speed Physical Layer in the 5 GHz Band, IEEE 802.11a WG/DS.0, New York: IEEE, 1999; IEEE, Amendment to IEEE Std 802.11, as Amended by IEEE Stds 802.11a–1999, 802.11b–1999, 802.11b–1999/Cor 1–2001, and 802.11d–2001, IEEE 802.11g WG, New York: IEEE, 2003.

Note: FHSS = frequency-hopping spread spectrum; DSSS = direct sequence spread spectrum; Ir = Infrared; OFDM = orthogonal frequency division multiplexing; CCK = complementary code keying.

## RELATIONSHIP BETWEEN RECEIVER SENSITIVITY AND THROUGHPUT

Table C.4 shows receiver sensitivity, data rate, and estimated throughput of 802.11b and 802.11g. The receiver sensitivity and data rate are shown in columns 2 and 3, respectively. These figures are from D-Link wireless card specifications [245].

The throughputs of 802.11b and 802.11g under the low load and normal conditions are 3 Mbps (27.3% of 11 Mbps) and 11 Mbps (20.4% of 54 Mbps), respectively (253, 366). The actual throughput, as indicated in column 4, is computed as follows:

Throughput of 802.11b = Data rate × 27.3% (C.1)

Throughput of 802.11g = Data rate × 20.4% (C.2)

## DATA RATE VERSUS TRANSMISSION RANGES OF 802.11B

TABLE C.5 Data Rate versus Transmission Ranges According to Path Loss Models

| Transmission Range | 1 Mbps | 2 Mbps | 5.5 Mbps | 11 Mbps |
|---|---|---|---|---|
| Receiver sensitivity for 10^-3 BER (transmit power: 15 dBm) | –93 dBm | –90 dBm | –87 dBm | –84 dBm |
| Open plan building (range factor per dB: 1.110) | 485 m | 354 m | 259 m | 189 m |
| Semi-open office (range factor per dB: 1.072) | 105 m | 85 m | 69 m | 56 m |
| Closed office (range factor per dB: 1.053) | 46 m | 40 m | 34 m | 29 m |

Source: A. R. Prasad et al., Wireless Personal Communications, 19, 57–79, 2001. Note: BER = bit error rate.

## ORINOCO 802.11B CARD SPECIFICATION

TABLE C.6 Orinoco 802.11b Card Specification

| | BPSK | QPSK | CCK5.5 | CCK11 |
|---|---|---|---|---|
| Receiver sensitivity | –94 dBm | –91 dBm | –87 dBm | –82 dBm |
| Range—open (m) | 550 | 400 | 270 | 160 |
| Range—Semi-open (m) | 115 | 90 | 70 | 50 |
| Range—closed (m) | 50 | 40 | 35 | 25 |
| Transmit power | 15 dBm or 32 mW | | | |
| Frequency | 2.472 GHz | | | |

Source: Proxim, http://www.proxim.com/products/wifi.

## INTERSIL HFA3861B DATA SHEET: BER, SNR, AND MODULATION

| SNR (dB) | BPSK (1 Mbps) | QPSK (2 Mbps) | CCK5.5 (5.5 Mbps) | CCK11 (11 Mbps) |
| :--- | :--- | :--- | :--- | :--- |
| 5 | 5 x 10⁻² | 6 x 10⁻² | 4 x 10⁻² | 1.2 x 10⁻² |
| 6 | 5 x 10⁻² | 6 x 10⁻² | 1.3 x 10⁻² | 6 x 10⁻³ |
| 7 | 1.2 x 10⁻² | 1.7 x 10⁻² | 4.1 x 10⁻³ | 2 x 10⁻³ |
| 8 | 4.1 x 10⁻³ | 6 x 10⁻³ | 1.3 x 10⁻³ | 7 x 10⁻⁴ |
| 9 | 1.1 x 10⁻³ | 1.7 x 10⁻³ | 3.3 x 10⁻⁴ | 2.5 x 10⁻⁴ |
| 10 | 2.2 x 10⁻⁴ | 4 x 10⁻⁴ | 8 x 10⁻⁵ | 8 x 10⁻⁵ |
| 11 | 4 x 10⁻⁵ | 6.3 x 10⁻⁵ | 1.5 x 10⁻⁵ | 2.7 x 10⁻⁵ |
| 12 | 2.9 x 10⁻⁶ | 8.9 x 10⁻⁶ | 2.7 x 10⁻⁶ | 8 x 10⁻⁶ |
| 13 | 3.6 x 10⁻⁷ | 1.3 x 10⁻⁴ | 5 x 10⁻⁷ | 1.9 x 10⁻⁶ |
| 14 | 4 x 10⁻⁸ | 2.7 x 10⁻⁷ | 5 x 10⁻⁸ | 3.9 x 10⁻⁷ |
| 15 | 3 x 10⁻⁹ | 4 x 10⁻⁸ | 1 x 10⁻⁸ | 1.02 x 10⁻⁷ |
| 16 | 1.8 x 10⁻¹⁰ | 4 x 10⁻⁹ | 1.1 x 10⁻⁹ | 3 x 10⁻⁸ |
| 17 | 1.8 x 10⁻¹⁰ | 4 x 10⁻⁹ | 1.1 x 10⁻⁹ | 4 x 10⁻⁹ |

Source: http://www.datasheetdir.com/HFA3861B+Wireless.
Note: BER = bit error rate; SNR = signal-to-noise ratio.

## Appendix D: Additional Results for Chapter 12

The simulation results presented in this appendix are obtained with N = 10 stations, packet length of 1,500 bytes, Pareto arrivals, and the shadowing propagation model (Figures D.1-D.7). (Note: BER = bit error rate; WLAN = wireless local area network; TCP = Transmission Control Protocol; DCF = distributed coordination function; RTS-CTS = request to send-clear to send; MDT = mean deviation of throughput; CLD = cross-layer design.)

## IMPACT OF NS-2.31 CHANNEL BER ON WLAN PERFORMANCE

![](img/05f64174de24f24a990b134b347a6569_454_0.png)

FIGURE D.1 Network throughput versus load for TCP traffic.

## TCP Traffic

![](img/05f64174de24f24a990b134b347a6569_455_0.png)

FIGURE D.2 Network packet delay versus load for TCP traffic.

## TCP Traffic

![](img/05f64174de24f24a990b134b347a6569_455_1.png)

FIGURE D.3 MDT fairness versus load for TCP traffic.

![](img/05f64174de24f24a990b134b347a6569_456_0.png)

FIGURE D.4 Network packet drop ratio versus load for TCP traffic.

## CROSS-LAYER WLAN DESIGN

![](img/05f64174de24f24a990b134b347a6569_456_1.png)

FIGURE D.5 Network throughput with and without CLD for TCP traffic.

![](img/05f64174de24f24a990b134b347a6569_457_0.png)

FIGURE D.6 Network packet delay with and without CLD for TCP traffic.

![](img/05f64174de24f24a990b134b347a6569_457_1.png)

FIGURE D.7 MDT fairness with and without CLD for TCP traffic.

## Index

- A
- access method, 351
- access points (AP)
  - ad hoc network deployment, 323
  - computer laboratory, 325
  - defined, 351
  - deployment of WLANs, 323
  - evolutionary path for adoption, 322
  - infrastructure network deployment, 324
  - performance study, 802.11a networks, 329
  - residential house environment, 326
- access points (AP), configuration and placement
  - accuracy, 191
  - discussion, 189-191, 193-196
  - experiment, 192-193
  - implications, 191-192, 198-199
  - introduction, 11, 182-184
  - key terms, 200
  - methods, 184-188
  - mini-projects, 201
  - non-LOS conditions, 194-196
  - procedure and resources, 188-189
  - results, 189-191, 193-196
  - semi-LOS conditions, 193-194
  - simulation, 196-198, 199
  - summary, 200
  - validation, 191
- accuracy
  - AP configuration and placement, 191
  - radio propagation study, obstructed office space, 140-141
  - radio propagation environments, 130-131
- signal strength and traffic type effect, 304
- simulation study, obstructed office space, 145
- acknowledgment (ACK) packet defined, 351
- proposed CLD design framework, 264
- adapting routing protocol development, 330-331
- Address Resolution Protocol (ARP), 351
- ad hoc networks defined, 351
- deployment, single-floor office scenario, 323-324
- mini-project, 248
- radio propagation environment, 125-126
- signal strength and traffic type effect, 299-300
- ad hoc on-demand distance vector (AODV), see also Mobile ad hoc networks (MANETs)
  - comparisons, 78, 80-82
  - overview, 72, 74-75, 76
  - performance, 80, 82-87
  - proposed MANET improvement, 85-87, 88
- adjacent layers, merging, 94
- algorithms
  - backoff, 57
  - cross-layer design, 262-264
  - mini-projects, 90, 248, 272
  - temporally ordered routing algorithm, 75, 77-78, 79
  - animation, 351
- AODV, see Ad hoc on-demand distance vector (AODV)
- AP, see Access points (AP)

