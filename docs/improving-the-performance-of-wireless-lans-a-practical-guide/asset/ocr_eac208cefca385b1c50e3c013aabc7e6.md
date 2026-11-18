```
Get channel BER from the received signal;
if (BER <= 10^-6)
channel_state = GOOD_BER;
else if (BER <= 10^-3)
channel_state = BAD_BER;
else
channel_state = VERYBAD_BER;
Share the channel state information with the MAC
protocol; // (Fig. 12.8)
```

FIGURE 12.7: The pseudocode of the channel prediction algorithm.

MAC protocol modeling: The 802.11 networks are slotted where a station is allowed to transmit a packet at the beginning of an empty slot and the slot length is equivalent to a packet transmission time. A slot can be either busy or empty. A single bit (B) in the header represents slot status. An empty slot has B = 0 and a slot carrying a packet has B = 1. Table 12.7 defines the two types of slot.

Figure 12.8 outlines the transmission control algorithm to be executed at each active station on the network. The proposed C-BUMA schedules a packet for transmission based on the knowledge of CSI obtained from the received packet. As mentioned earlier, this channel-aware MAC protocol improves the network performance further by scheduling three packets (optimum buffer unit length) for stations that gain network access in good channel states.

When the channel state is bad (BAD_BER), the C-BUMA transmits a single packet by setting the buffer unit length to one (as DCF). However, when the channel is in a fade (VERYBAD_BER), there would not be any viable communication between the source and the destination. Therefore, source/destination suspends the transmission for an average fade duration, which depends on the Doppler frequency and the root mean square

# TABLE 12.7 Busy and Empty Slot

| Slot Status | Definition |
| :--- | :--- |
| Busy | A slot is occupied carrying a packet. |
| Empty | A slot does not carry a packet at present; can be used for future transmission. |