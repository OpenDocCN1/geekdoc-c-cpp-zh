```
# ethtool -S Lan1 | grep -i errors
    rx errors: 0
    tx errors: 0
    rx length errors: 0
    rx over errors: 0
    rx crc errors: 0
    rx frame errors: 0
    rx missed errors: 0
    tx_aborted_errors: 0
    tx carrier errors: 0
    tx fifo errors: 0
    tx heartbeat_errors: 0
    tx_window_errors: 0
    rx_long_length_errors: 0
    rx_short_length_errors: 0
    rx_align_errors: 0
    rx_csum_offload_errors: 0
```

Figure 2-20: Using ethtool to View NIC Error Counters

The specific fields we are interested in are:

+   - `rx_errors`: (frames with an error; sum of all values listed below)
+   - `rx_length_errors`
+   - `rx_crc_errors`
+   - `rx_frame_errors`
+   - `rx_align_errors`

Any nonzero values here could indicate a bad cable, or the presence of electromagnetic interference near the network cable, especially if the cable run is in excess of 50 meters. Try using a new cable that is at least Cat5 rated for short runs; if the condition persists with a Cat5e cable you may want to try a Cat6 cable which is somewhat more resistant to interference than Cat5e over longer cable runs. Also if the “carrier” counter for that interface is nonzero, it is possible that the RX-ERR counter got incremented when link integrity was lost during the reception of a frame, thus causing a single mangled frame to increment the RX-ERR counter.