CPVIEW.Overview                                 17Dec20
[17Dec2019 8:37:19] HISTORY. Use [-],[+] to change timestamp
Overview SysInfo Network CPU I/O Software-blades Hardware-Health :
CPU:
Num of CPUs:   N/A
    CPU      Used
    -        -
--------------------------------------------------------------------------------
Memory:
              Total MB   Used MB   Free MB
Physical      N/A        N/A       N/A
FW Kernel     N/A        N/A       N/A
Swap          N/A        N/A       N/A
--------------------------------------------------------------------------------

Figure 13-176: Using cpview in Historical Mode

(Note: timestamps can no longer be entered on the command line following the -t option starting in R80.30, see sk163804: CPView history does not work in R80.30)

The circled status bar in cpview will be colored green (not shown) thus indicating that cpview is in history mode and is not currently showing live statistics. Now press the "+" key to begin stepping forward, minute by minute. The beauty of this approach is that you can visit almost any page in cpview at whatever point in time you are currently viewing.

For the sar command, we might start by checking core utilization starting at 1:30pm on November 19th with this command:

```
sar -f /var/log/sa/sa19 -s 13:30:00 -P ALL
```