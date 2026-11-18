![](bbox=[0.13, 0.08, 0.87, 0.4])

FIGURE 12.5 Network mean packet drop ratio versus load for UDP traffic.

RTS-CTS achieves the same superior performance with and without BER (see also Appendix D, Figure D.4).

The effect of BER on network mean packet drop ratios for UDP traffic is illustrated in Figure 12.5. The packet drop ratios steadily increase at loads >50%. Clearly, the networks with and without RTS-CTS achieve better packet drop ratios using channel BER than without BER.

The main conclusion is that for TCP, either RTS-CTS or BER reduces the packet drop ratio, and for UDP it appears that RTS-CTS has a significantly larger effect than BER on the reduction of the packet drop ratio.

# PROPOSED PHY-MAC LAYER DESIGN FRAMEWORK

Figure 12.6 shows a block diagram of the proposed PHY-MAC-based CLD framework. The proposed CLD framework differs from the earlier work described in the “CLD Optimization: A Review of Literature” section. In the framework, radio propagation modeling (i.e., PHY layer) and the MAC protocol are integrated into one single layer. The propagation modeling predicts the wireless channel state and shares the channel status information (CSI) with the channel-aware MAC protocol (discussed later in this section), so that the MAC protocol can operate and maintain a better quality of service (QoS) even in the harsh propagation environments. Having access to the CSI before transmitting a packet, the MAC protocol