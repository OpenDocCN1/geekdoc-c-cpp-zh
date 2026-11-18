# TABLE 7.3 Effect of Tx-Rx Separation on Throughput for 802.11b under LOS Conditions in the Basement (135.9 MB, 11 Mbps)

| Tx-Rx Separation (m) | Transmission Time (s) | Throughput (Mbps) | Throughput Degradation (%) |
|---|---|---|---|
| 1 | 228 | 4.69 | 0 |
| 5 | 228 | 4.69 | 0 |
| 10 | 230 | 4.65 | 0.85 |
| 15 | 230 | 4.65 | 0.85 |
| 20 | 232 | 4.62 | 1.49 |
| 25 | 232 | 4.62 | 1.49 |
| 30 | 234 | 4.57 | 2.56 |
| 43 | 244 | 4.39 | 6.39 |

The throughput degradation is computed as follows:

```
Throughput_Degradation = \frac{T_{ref} - T_{ind}}{T_{ref}} \times 100\% (7.1)
```

where T_ref is the reference throughput and T_ind is the individual station throughput.

Table 7.3 shows that throughput decreases slightly with increasing Tx-Rx separation, except for distances between 1 and 5 m, 10 and 15 m, and 20 and 25 m. However, this decrease in throughput is not very significant. For example, when the distance between Tx and Rx is 43 m, the throughput degradation is only 6.4%. This is mainly due to the LOS path between the Tx and Rx in the basement. The throughput measurement experiment can easily be scaled up to some 50 to 60 m of Tx-Rx separation (i.e., 100 to 120 m diameter) without serious performance degradation as long as Tx is in LOS with Rx [234].

The main conclusion is that the 802.11b WLAN can be used in large halls, such as conference rooms and lecture theaters, to provide effective wireless connectivity, as long as Tx is in LOS with Rx.

# Experiment 3: Effect of Office Wall Partitions

Experiment 3 was also conducted in the Environment A office space. Figure 7.15 shows the layout of the floor before the permanent offices shown in Figure 7.12 were constructed. In Figure 7.15, a number of workspaces are located in the open-space area. These workspaces were created using temporary half-height partitions (labeled as “temporary office