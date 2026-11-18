| Parameter | Value |
| :--- | :--- |
| Data rate | 54 Mbps |
| Access point (AP) | 802.11g |
| Wireless cards (clients and servers) | 802.11g |
| Transmit power (AP, client, and server) | 32 mW |
| RSS threshold (receiver sensitivity) | -88, -77, -66 dBm |
| Traffic type | Voice, video |
| Application | VoIP, video-conferencing |
| VoIP encoder | VoIP quality |
| VoIP packet payload | 160 bytes |
| Video-conferencing encoder | VCR quality video |
| Video encoding rate (frame rate) | 30 frames/s |
| Request to send-clear to send (RTS-CTS) | Off |
| Frame fragmentation | Off |
| Buffer length (AP and clients) | 2,048,000 bits |
| Simulation time | 1 h |

VoIP and video-conferencing applications are included in their respective profiles to enable the proper operation of the simulation models.

Table 14.12 lists the parameter values that were used in the performance study simulation of voice and video traffic over an 802.11g network. Each simulation is run for 1 h of simulated time to obtain steady-state results. The observations collected during the initial 20-min transient period are not included in the final simulation results. It should be noted that there was no traffic on the network for the first 105 s to allow for the networking hardware to settle.

In the simulation of VoIP, the voice encoder was set to VoIP quality, which is very similar to G.711 with a VoIP payload length of 160 bytes. For video-conferencing, a videocassette recorder (VCR) quality video is used with a rate of 30 frames/s.

# Simulation Results

The results obtained from simulation runs for voice and video traffic are presented in this section.

# Performance of VoIP Traffic

The effect of increasing VoIP wireless clients on end-to-end packet delay is illustrated in Figure 14.6. The end-to-end packet delay increases slightly with client numbers. The maximum end-to-end packet delay is about 65 ms for N = 15 clients, which is acceptable for VoIP QoS requirements.