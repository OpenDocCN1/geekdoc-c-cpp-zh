# The “top” & “free” Gaia/Linux Commands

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

On the %Cpu (s) line is a real-time summary of your firewalls processing load, averaged across all cores. On most production firewalls that have User Space Firewall (USFW) disabled, the majority of CPU time is expended in system/kernel space (sy) and processing soft interrupts (si). Let’s examine each field in detail.

# Top Output: “us” – Process Space

CPU cycles being used to service processes. You may see a large number of fw_worker processes (if USFW is disabled) and fwk* processes (if USFW is enabled)