

### Table 2: Relative Performance Impact of Various Firewall Features

| Feature | Performance Impact | Notes |
|---|---|---|
| Firewall & NAT | Low | Always enabled |
| IPSec VPN | Low->Medium | Dependent on amount of encrypted/decrypted traffic, AES-NI presence |
| Mobile Access | Low->Medium | Dependent on amount of VPN traffic, Sticky Decision Function forced w/ ClusterXL Load Sharing |
| IPS | Low->High | Highly Variable |
| Anti-Bot | Medium** | |
| Anti-Virus | Medium->High** | |
| Identity Awareness | Low | Heavy use of firewall processes in a large Windows Domain if Identity Agent is not used |
| Monitoring | Low | |
| App. Control & URLF | Low** | |
| Content Awareness | Medium->High** | Heavy use of firewall processes*** |
| DLP | Very High** | Heavy use of firewall processes*** |
| Threat Emulation | Medium** | Some use of firewall processes*** |
| Threat Extraction | Medium** | Some use of firewall processes*** |
| QoS | Low | Handled by SecureXL in R80.20+ |

** Potentially Very High Performance Impact if HTTPS Inspection is enabled for this blade via the HTTPS Inspection Policy (covered in Chapter 11).

*** “Trips” to process space for traffic handling are covered in Chapter 11.

## The "top" & "free" Gaia/Linux Commands

Question: What is the current CPU load on the firewall?
Answer: From expert mode run the command top. Immediately your entire screen will be populated with a list of the busiest processes on the system. The line we want to focus on is here:

```
top - 13:26:41 up 1:19, 2 users, load average: 0.21, 0.23, 0.23
Tasks: 202 total, 1 running, 201 sleeping, 0 stopped, 0 zombie
%Cpu(s): 0.1 us, 0.3 sy, 0.0 ni, 99.6 id, 0.0 wa, 0.0 hi, 0.0 si, 0.0 st
KiB Mem : 12179708 total, 9934580 free, 1152876 used, 1092272 buff/cache
KiB Swap: 8385924 total, 8385924 free, 0 used. 10276736 avail Mem
```

| PID | USER | PR | NI | VIRT | RES | SHR | S | %CPU | %MEM | TIME+ | COMMAND |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 17383 | admin | 0 | -20 | 214722 | 655816 | 202740 | S | 5.9 | 5.4 | 4:29.44 | 5 fwk0_dev- |
| 32011 | admin | 20 | 0 | 7038 | 1532 | 1024 | R | 1.0 | 0.0 | 0:00.33 | 5 top__ |
| 1 | admin | 20 | 0 | 2584 | 680 | 576 | S | 0.0 | 0.0 | 0:01.50 | 0 init |
| 2 | admin | 20 | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.03 | 1 kthreadd |
| 3 | admin | 20 | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.01 | 0 ksoftirqd/ |
| 4 | admin | 20 | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.00 | 0 kworker/+ |
| 5 | admin | 0 | -20 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.00 | 0 kworker/+ |
| 7 | admin | rt | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.03 | 0 migration+ |
| 8 | admin | 20 | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.00 | 0 rcu_bh |
| 9 | admin | 20 | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:03.19 | 0 rcu_sched |
| 10 | admin | 20 | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.00 | 0 rcub/0 |
| 11 | admin | 20 | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.19 | 0 rcus/0 |
| 12 | admin | rt | 0 | 0 | 0 | 0 | S | 0.0 | 0.0 | 0:00.02 | 0 watchdog+ |

Figure 4-36: top Command Showing Aggregate CPU Load

On the %Cpu(s) line is a real-time summary of your firewall's processing load, averaged across all cores. On most production firewalls that have User Space Firewall (USFW) disabled, the majority of CPU time is expended in system/kernel space (sy) and processing soft interrupts (si). Let’s examine each field in detail.

### Top Output: “us” – Process Space

CPU cycles being used to service processes. You may see a large number of fw_worker processes (if USFW is disabled) and fwk* processes (if USFW is enabled) using quite a bit of CPU. This is normal on systems with CoreXL enabled (we will cover CoreXL in detail in Chapter 6). The fw_worker process represents a Firewall Worker kernel instance on a multi-core Check Point firewall that utilizes CoreXL when USFW is disabled. The fwk* processes represent the Firewall Workers running in process space when USFW is enabled. If an excessive amount of CPU time (>40%) is being expended by processes other than fw_worker/fwk*, the situation may warrant further examination. Ignore any processes shown enclosed in brackets [ ] as these are Gaia kernel/system threads. Further down on the top display you will be able to see the top processes that are currently consuming CPU. Look at the %CPU column. Is there one process using large amounts of CPU? It could be a runaway process or one that is crashing and restarting constantly. Run the command cpwd_admin list:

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
SVR         7770  E     1       [08:05:41] 15/3/2015 N  SVRServer
CPSEAD      7852  E     1       [08:06:02] 15/3/2015 N  cpsead
CPWMD       7924  E     1       [08:06:04] 15/3/2015 N  cpwd -D -
CPHTTPD     7927  E     1       [08:06:04] 15/3/2015 N  cp_http_se
DASERVICE   7952  E     1       [08:06:04] 15/3/2015 N  DAService_
```

Figure 4-37: Using cpwd_admin list to Find Restarting Firewall Processes

This command shows the last time a key firewall process was restarted. The START_TIME values for all processes monitored by the Check Point Watchdog Daemon (cpwd) should be very close to each other, and roughly correspond to when the system was first booted. Use the uptime command to confirm. If the START_TIME of one of the processes isn't close to the others, take a look in the directory /var/log/dump/usermode on the firewall as there may be core dumps present for any processes that have crashed. These core dumps can be submitted to the Check Point TAC for a root cause determination. Enterprising individuals can attempt to do some postmortem analysis of the core file themselves by extracting the function stack, which can indicate what specific operations were being attempted at the moment of termination. This procedure requires the installation of the GDB debugger and is documented here: sk77080: How to use GDB to get function stack from User Mode process. Also the cpview tool can be used to track a running count of monitored processes restarted by cpwd:

```
CPVIEW.Overview

Overview SysInfo Network CPU Software-blades Advanced
- More info available by scrolling up -
Concurrent connections          5
--------------------------------------------------------------------------------
Disk space (top 3 used partitions):

Partition   Total MB   Used MB   Free MB
/           14,878     8,059     6,051
/boot       288        23        250
/var/log    39,677     1,597     36,031
--------------------------------------------------------------------------------
Events:

# of monitored daemons crashes since last cpstart   0
```

Figure 4-38: Viewing Monitored Daemon Crashes from cpview

For certain processes there is a log file available which may prove helpful if the process is logging any errors just before terminating abnormally:

- fwd: $FWDIR/log/fwd.elg
- vpnd: $FWDIR/log/vpnd.elg
- cpd: $CPDIR/log/cpd.elg
- dlpu: $FWDIR/log/dlpu.elg
- ted: $FWDIR/log/ted.elg
- scrubbd: $FWDIR/log/scrubbd.elg
- rad: $FWDIR/log/rad.elg

For example to look at the latest entries in the **fwd** process log, type `tail $FWDIR/log/fwd.elg`. To identify the function of these or any other daemon process names that may be encountered, consult sk97638: Check Point Processes and Daemons.

But suppose you see a strange-looking process hogging the CPU in the **top** output:

| PID | USER | PR | NI | VIRT | RES | SHR | S | %CPU | %MEM | TIME+ | COMMAND |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 15215 | admin | 25 | 0 | 660m | 180m | 144m | R | 94 | 0.0 | 2019:18:16 | /bin/cat |

Figure 4-39: A Process Consuming Excessive CPU

Huh? Why is the **cat** command eating so much CPU and what process launched this beast? The built-in Gaia tool **pstree** can help give us the answer:

```
[Expert@gw:0]# pstree
init+-acpid
|-cpwd+-+-CpvnWMD
| |-fw_full+-+cp_file_convert---20*[cp_file_convert]
| |-scrubd---configure_scrub---configure_scrub-+-cat
| | |-fold
| | `-tr
|
```

Figure 4-40: Using pstree to Help Identify a CPU-Hogging Process

As it turns out this process is related to the **scrubbd** process which sk97638: Check Point Processes and Daemons lists as part of the Threat Extraction blade feature. Using

