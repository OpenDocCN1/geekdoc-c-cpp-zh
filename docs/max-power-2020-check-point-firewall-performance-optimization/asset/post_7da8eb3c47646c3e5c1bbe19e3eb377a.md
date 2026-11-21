
CPVIEW.Overview                                 17Dec20
[17Dec2019 8:37:19] HISTORY. Use [-],[+] to change timestamp
Overview SysInfo Network CPU I/O Software-blades Hardware-Health :

CPU:
Num of CPUs:   N/A

| CPU | Used |
|:---:|:---:|
| - | - |

| | Total MB | Used MB | Free MB |
|:---:|:---:|:---:|:---:|
| Physical | N/A | N/A | N/A |
| FW Kernel | N/A | N/A | N/A |
| Swap | N/A | N/A | N/A |

Figure 13-176: Using cpview in Historical Mode

(Note: timestamps can no longer be entered on the command line following the -t option starting in R80.30, see sk163804: CPView history does not work in R80.30)

The circled status bar in cpview will be colored green (not shown) thus indicating that cpview is in history mode and is not currently showing live statistics. Now press the "+" key to begin stepping forward, minute by minute. The beauty of this approach is that you can visit almost any page in cpview at whatever point in time you are currently viewing.

For the sar command, we might start by checking core utilization starting at 1:30pm on November 19th with this command:

```
[Expert@FW0:]# sar -f /var/log/sa/sa19 -s 13:30:00 -P ALL
Linux 3.10.0-693.x86_64 (fw) 12/19/19 _x86_64_ (72 CPU)
13:30:01 CPU %user %nice %system %iowait %steal %idle
13:30:01 all 0.05 0.00 0.07 0.00 0.00 99.87
13:40:01 0 0.00 0.00 0.07 0.00 0.00 99.93
13:40:01 1 0.00 0.00 0.00 0.00 0.00 100.00
13:40:01 2 0.00 0.00 0.00 0.00 0.00 100.00
13:40:01 3 0.00 0.00 0.00 0.00 0.00 100.00
13:40:01 4 0.00 0.00 0.00 0.00 0.00 100.00
13:40:01 5 0.11 0.00 0.18 0.00 0.00 99.71
13:40:01 6 0.07 0.00 0.08 0.00 0.00 99.84
13:40:01 7 0.08 0.00 0.26 0.00 0.00 99.66
13:40:01 8 0.08 0.00 0.12 0.00 0.00 99.79
13:40:01 9 0.12 0.00 0.16 0.03 0.00 99.70
13:40:01 10 0.06 0.00 0.07 0.00 0.00 99.87
13:40:01 11 0.09 0.00 0.12 0.00 0.00 99.79
13:40:01 12 0.10 0.00 0.08 0.00 0.00 99.81
13:40:01 13 0.06 0.00 0.07 0.00 0.00 99.87
13:40:01 14 0.07 0.00 0.09 0.00 0.00 99.85
13:40:01 15 0.07 0.00 0.08 0.00 0.00 99.86
```

Figure 13-177: Using sar in Historical Mode

We can see overall and individual core utilization just prior to the problem period and continuing into the problem period. Later in this chapter we will use both of these tools to help determine why performance was degraded. For more information about sar see sk112734: How to collect System Activity Report using the "sar" command.

## Graphing sar Data – ksar and sadf

While the historical data reported by the sar command can be useful, it can definitely be overwhelming unless you have a good idea of what you are looking for. A picture is worth a thousand words, so if you find yourself staring down the barrel of hours and hours of poring through sar data trying to find a performance problem, consider the ksar tool. ksar can be used to browse and graph sar data like this:

![](img/5214c9d373b0b50ce0e82c177e1d30e2_463_0.png)

Figure 13-178: Using ksar to Graph sar Data

While not included with the Gaia operating system, **ksar** can be downloaded for free from https://sourceforge.net/projects/ksar.

If your organization already has a third-party network monitoring and graphing utility in use, sar data can be exported using the Linux **sadf** tool which is built-in to Gaia.

**sadf** can take **sar** data and output it into XML format (**-x** option) or a relational database format (**-d** option) which permits the **sar** data to be easily imported into your third-party utility for further analysis and graphing.

## SmartView Historical Report Graphs

Included for completeness is the little-known capability of the SmartView Monitor GUI to provide historical network & CPU activity reports. While the available granularity of these reports falls off considerably after 24 hours has passed, they can be useful to establish visual trends over a long period of time such as firewall CPU utilization and network activity. There are a couple of prerequisites that must be met for these SmartView Monitor reports to be available:

- The Security Management Server must have a Monitoring blade (CPSB-MNTR) license present.
- The “Monitoring” checkbox must be set on the firewall object for which you want to run the reports (and policy must have then been installed to the firewall) so it can commence gathering the needed statistics.
- On the “Monitoring software blade” screen of the firewall object, make sure all checkboxes are selected to maximize the amount of historical data available. (Note that this screen will not be present at all unless the “Monitoring” checkbox is set on the firewall object)

Right-click “Custom” in the SmartView Monitor as shown to get started:

![](img/5214c9d373b0b50ce0e82c177e1d30e2_465_0.png)

Figure 13-179: SmartView Monitor Historical Reports

Many elements of these SmartView Monitor Traffic/Counters reports (subject to the prerequisites mentioned earlier) can also be accessed from the R80+ SmartConsole:

![](img/5214c9d373b0b50ce0e82c177e1d30e2_466_0.png)

## Figure 13-180: SmartConsole Historical Reports

For R80+ management, assuming SmartEvent is licensed and enabled on the Security Management Server, an additional historical network activity report is also available from the SmartConsole:

![](img/5214c9d373b0b50ce0e82c177e1d30e2_467_0.png)

Figure 13-181: SmartView Historical Network Activity Report

## Gaia System & Network Checks

Our two main weapons for examining Gaia system/network statistics are **cpview** and **sar**. The historical statistics presented by these tools are distinct from each other, and gathered in very different ways as discussed earlier.

For this stage of our investigation, we will focus on the historical CPU, memory, and network utilization of the firewall in our quest to locate the performance problem. Spikes in any of these statistics around the time of the performance issue should most definitely be investigated further. The following table summarizes the useful options we can pass to **sar**, the equivalent screen in **cpview** (if applicable), and the preferred tool:

## Table 11: sar vs. cpview for Viewing Historical Data

| sar Option | cpview Screen | Preferred Tool & Notes |
| :--- | :--- | :--- |
| -n DEV | Network...Interfaces...Traffic | cpview - Both tools show similar network traffic statistics, but cpview has better time granularity |
| -n EDEV | Network...Interfaces...Traffic ..."Errors and Drops" | sar - Shows network error counters incremented per 10-minute interval, cpview shows only running error totals |
| -P ALL -u | CPU | cpview - Both tools show similar CPU utilization data, but cpview has better time granularity |
| -r | Overview..."Memory" | sar - Shows more detailed memory stats including memory allocated for buffering/caching |
| N/A | Overview..."Network" | cpview - Check for sudden increases in new "Connections/sec", "Concurrent connections" & "Packets/sec" |
| -d | I/O..."Overview" | cpview - Better time granularity for disk I/O spikes |
| -A | N/A | Dump all possible data/screens once |

## Check Point Firewall Software Checks

If after examining the historical Gaia system and network statistics in the last section, the cause of the poor performance has still not been identified, it is time to examine the Check Point firewall software side of things. Typically performance problems will not be indicated by an explicit drop/block/reject log entry in the firewall logs, however try invoking these log filters in the “Logs & Monitor” SmartConsole tab (R80+) around the time of the performance issue and see if anything interesting pops up:

- type:Control
- type:"System Alert"
- "Aggressive Aging" (shows if Aggressive Aging was invoked due to high load)
- "Quota" (to check if a network bandwidth/connections quota was exceeded)

The following screenshot shows the type:Control filter in action:

![](img/5214c9d373b0b50ce0e82c177e1d30e2_469_0.png)

## Figure 13-182: Using the “type:Control” Log Filter

As mentioned in the prior section, also be sure to visit the cpview screen “Overview...Network” around the time of the issue in history mode, to ensure there was not a sudden spike in concurrent or new connections.
