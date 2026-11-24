```
Epoch #1 Score:-299.0
Epoch #2 Score:-299.0
Epoch #3 Score:-299.0
Epoch #4 Score:-299.0
Epoch #5 Score:-299.0
Epoch #6 Score:-299.0
Epoch #7 Score:-299.0
```

After the seventh epoch, the score begins to increase.

```
Epoch #8 Score:-96.0
Epoch #9 Score:5760.0
Epoch #10 Score:5760.0
Epoch #11 Score:5760.0
Epoch #12 Score:5760.0
Epoch #13 Score:5760.0
Epoch #14 Score:5760.0
Epoch #15 Score:5760.0
Epoch #16 Score:5760.0
Epoch #17 Score:6196.0
Epoch #18 Score:6196.0
Epoch #19 Score:6196.0
```

The score will hover at 6,196 for awhile, but will improve at a later epoch.

```
Epoch #45 Score:6275.0
Epoch #46 Score:6275.0
Epoch #47 Score:7347.0
Epoch #48 Score:7347.0
Epoch #49 Score:7460.0
Epoch #50 Score:7460.0
```

By the 50th epoch, a score of 7,460 has been achieved. The training techniques used in this chapter make extensive use of random numbers. As a result, when you run this example, you may get entirely different scores.

More epochs may have produced a better trained neural network; however, the program limits it to 50. This number usually produces a fairly skilled neural pilot. Once the network is trained, we run the simulation with the winning pilot. We display the telemetry at each second.

The neural pilot kept the craft aloft for 911 seconds. So, we will not show every telemetry report. However, we will highlight some of the interesting actions that this neural pilot learned. The neural network learned it was best to just let the craft freefall for awhile.