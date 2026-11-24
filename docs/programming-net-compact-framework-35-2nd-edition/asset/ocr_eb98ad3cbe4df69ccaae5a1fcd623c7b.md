# TABLE 2.3: HTC Kaiser Average Backlight Power Consumption

| Backlight Level | Hardware Measure | Battery Life (Hours) | Software Measure | Delta |
|---|---|---|---|---|
| 1 | 167 mW | 34 | 188 mW | +21 |
| 2 | 184 mW | 31 | 201 mW | +17 |
| 3 | 217 mW | 26 | 223 mW | +6 |
| 4 | 259 mW | 22 | 256 mW | -3 |
| 5 | 304 mW | 19 | 317 mW | +13 |
| 6 | 351 mW | 16 | 350 mW | -1 |
| 7 | 397 mW | 14 | 384 mW | -13 |
| 8 | 439 mW | 13 | 438 mW | -1 |
| 9 | 480 mW | 12 | 467 mW | -13 |
| 10 | 522 mW | 11 | 522 mW | 0 |

column in Table 2.4 provides the average power consumption over ten seconds, as reported by the Monsoon software. We calculated the hours of battery life that could be expected at each level of power consumption, to put our numbers into perspective (calculations are based on the standard battery for this device, which has a capacity of 4,995 mWh). Notice that the lowest backlight setting allows you to triple your battery life (to 34 hours) compared to the highest backlight setting (only 11 hours). Clearly, the backlight setting impacts battery life.

We used both hardware and software methods to measure the power usage and were initially pleased to see that the difference (in the column marked “Delta”) was relatively small. As we looked more closely at the data—especially the graphical output created by the hardware power monitor software—we realized our numbers seemed a little high. We were, after all, measuring average power consumption, but a close study of the power consumption graph shows an even lower baseline power consumption. Figure 2.5 shows a graph of the power consumption during the transition from level 10 to level 1 when the backlight timer expires.

Our initial values (in Table 2.2) are not as accurate because other activities running in the background consume power, creating spikes several times per second. By studying the graph, however, it becomes clear that the baseline power when the backlight is at its highest, brightest setting