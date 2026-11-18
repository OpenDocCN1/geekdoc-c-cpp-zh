bit error model is extended to the IP layer using cross-layer mappings. The resulting IP packet error process model preserves bit error processing and captures specific peculiarities of protocols at the PHY and data link layers.

# Rate-Proportional 802.11 Fairness

It is well known that 802.11 networks are unfair because they attempt to enforce channel access fairness by giving each station an equal probability of accessing a wireless medium for each transmission. Consequently, low-bit-rate stations occupy the medium for a far greater proportion of the time than high-bit-rate stations. To overcome this unfairness problem, Dunn et al. [226] proposed a CLD scheme that provides rate-proportional fairness to the 802.11 networks. The idea is to adjust the message length at the IP layer to reduce the number of bytes per packet sent by low-bit-rate stations while allowing higher-bit-rate stations to send full-length packets.

# Rayleigh Channel Predictability

Pham et al. [227] proposed a CLD approach that employs the predictability of Rayleigh fading channels to improve the performance of ad hoc networks. The key idea is to share channel status information (CSI) with the upper layers. Having CSI before packet transmissions, the upper layers know whether the channel is good enough to guarantee a successful transmission. This approach was shown to improve network throughput and reduces packet losses.

# Joint PHY-MAC Layer Design

Madueno and Vidal [210] proposed a joint PHY-MAC layer design of the broadcast protocol in ad hoc networks. The key idea is retransmission combining, which is adopted from the network-assisted diversity multiple access (NDMA) scheme [228] proposed for resolving collisions over the random access channels of cellular systems. The benefits of retransmission combining for broadcasting in ad hoc networking are investigated in [210].

In addition to the above proposals, earlier works on CLD include the following. Shakkottai et al. [229] discussed the issues of cross-layering where the PHY and MAC layer knowledge is shared with higher protocol layers to allocate network resources and applications over the Internet. Conti et al. [230] proposed a CLD architecture called MobileMan to optimize the performance of mobile ad hoc networks. Performance is improved by increasing local interaction among protocols and decreasing remote communications. Dirani et al. [231] investigated cross-layer modeling