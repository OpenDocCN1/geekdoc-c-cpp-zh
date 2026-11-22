```
```
-mrtc-mode=auto -target-duration-types=short -no-allow-multiple-runs -no-analyze
-system -data-limit=100 -slow-frames-threshold=40 -fast-frames-threshold=100 --
/main.exe 10000000 SILENT
0.9300 Elapsed Seconds
Using result path 'C:\dv\CH16\5-WRAPEVERYTHING\r000cc'
Executing actions 75 % Generating a report
---
Average Concurrency: 12.710
Elapsed Time: 1.308
CPU Time: 15.551
Wait Time: 6.228
Executing actions 100 % done
```
```

Notice that the command-line collector reports which directory the results are stored in:

```
`Using result path 'C:\dv\CH16\5-WRAPEVERYTHING\r000cc'`
```

You can view the results by calling the GUI version of Amplifier XE from the command line:

```
`amplxe-gui ./r000cc`
```

In the bottom-up view of the results, you can read the Frame Time if you group the results by Frame Domain, Frame Type, Function, or Call Stack (which is available from the Grouping pull-down menu), as shown in Figure 16-3.

![](bbox=[0.1, 0.53, 0.76, 0.9])

FIGURE 16-3: View the timestamp for the benchmark by looking at the Frame Time