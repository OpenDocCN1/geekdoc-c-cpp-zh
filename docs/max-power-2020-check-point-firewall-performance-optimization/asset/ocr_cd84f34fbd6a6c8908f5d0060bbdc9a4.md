using quite a bit of CPU. This is normal on systems with CoreXL enabled (we will cover CoreXL in detail in Chapter 6). The fw_worker process represents a Firewall Worker kernel instance on a multi-core Check Point firewall that utilizes CoreXL when USFW is disabled. The fwk* processes represent the Firewall Workers running in process space when USFW is enabled. If an excessive amount of CPU time (>40%) is being expended by processes other than fw_worker/fwk*, the situation may warrant further examination. Ignore any processes shown enclosed in brackets [ ] as these are Gaia kernel/system threads. Further down on the top display you will be able to see the top processes that are currently consuming CPU. Look at the %CPU column. Is there one process using large amounts of CPU? It could be a runaway process or one that is crashing and restarting constantly. Run the command cpwd_admin list:

```
```
[Expert@firewall:0]# cpwd_admin list
APP         PID  STAT  #START  START_TIME           MON  COMMAND
HISTORYD    5695  E     1       [08:05:30] 15/3/2015 N  cpview_his
CPD         5698  E     1       [08:05:30] 15/3/2015 Y  cpd
MPDAEMON    5822  E     1       [08:05:31] 15/3/2015 N  mpdaemon ,
CPHAMCSET   6015  E     1       [08:05:35] 15/3/2015 N  cphamcset
CI_CLEANUP  6027  E     1       [08:05:40] 15/3/2015 N  avi_del_tm
CIHS        6031  E     1       [08:05:40] 15/3/2015 N  ci_http_se
FWD         6045  E     1       [08:05:41] 15/3/2015 N  fwd
FWM         6050  E     1       [08:05:41] 15/3/2015 N  fwm
STPR        6053  E     1       [08:05:41] 15/3/2015 N  status_prc
CPSM        6438  E     1       [08:05:44] 15/3/2015 N  cpsmon
CPVIEWD     6921  E     1       [08:05:59] 15/3/2015 N  cpviewd
SVR         7770  E     1       [08:06:02] 15/3/2015 N  SVRServer
CPSEAD      7852  E     1       [08:06:02] 15/3/2015 N  cpsead
CPWMD       7924  E     1       [08:06:04] 15/3/2015 N  cpwd -D -
CPHTTPD     7927  E     1       [08:06:04] 15/3/2015 N  cp_http_se
DASERVICE   7952  E     1       [08:06:04] 15/3/2015 N  DAService_
```
```

Figure 4-37: Using cpwd_admin list to Find Restarting Firewall Processes

This command shows the last time a key firewall process was restarted. The START_TIME values for all processes monitored by the Check Point Watchdog Daemon (cpwd) should be very close to each other, and roughly correspond to when the system was first booted. Use the uptime command to confirm. If the START_TIME of one of