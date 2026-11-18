![](bbox=[0.18, 0.08, 0.8, 0.42])

FIGURE 9.1 Basic operation of the BUMA protocol.

buffer unit mechanism, each packet transmission requires a separate set of overheads, including headers, interframe spaces, backoff time, CRC, and acknowledgments; in contrast, only one set of overheads would be used with the buffer unit mechanism. However, all these benefits come with a trade-off, a small processing delay at the stations. The transmission overheads of BUMA and DCF are analyzed in the “Protocol Overhead and Throughput Analysis” section. The processing delay at the stations is further addressed in the “Delay Performance” section.

BUMA does not require any additional control packets that might complicate protocol implementation and degrade overall system performance. The proposed scheme maintains compatibility with DCF, and does not

![](bbox=[0.15, 0.73, 0.85, 0.83])

CRC: Cyclic Redundancy Check MPDU: MAC Protocol Data Unit MSDU: MAC Segment Data unit

FIGURE 9.2 Frame structure of the BUMA protocol.