that met the criteria discussed earlier. However once the Firewall Worker instance hits 100% utilization with Priority Queues fully enabled (mode 9), the default First In, First Out (FIFO) queuing strategy is paused and all heavy connections receive minimum queuing priority on that particular Firewall Worker. Once the Firewall Worker instance drops below 100% utilization, normal FIFO processing of all packets resumes including those packets associated with elephant flows.

The easiest way to check if Priority Queuing has actually become active on a firewall due to high load is via the Advanced...PrioQ screen of the cpview tool:

```
CPVIEW.Advanced.PrioQ
-------------------------------------------
Overview SysInfo Network CPU Software-blades Advanced
-------------------------------------------
CPU-Profiler Memory Network SecureXL ClusterXL CoreXL PrioQ S
-------------------------------------------
Overview Instances
-------------------------------------------
PrioQ General Information
-------------------------------------------
PrioQ enabled 0
Number of active queues 8
Queue length limit 512
packet limit/conn 128
.
```

Figure 12-164: Checking Priority Queues Status with cpview

The Priority Queues feature is set to Evaluator-Only (mode 1) by default on a firewall that does not have USFW enabled, and I'd recommend leaving it that way unless you have conclusively identified the presence of elephant flows/heavy connections, and they are causing noticeable performance problems in your environment for connections that are delay-sensitive. While Priority Queues are still not fully enabled (mode 9) by default in R80.30, it is a mature feature and is very likely to be fully enabled by default in future releases. To enable full Priority Queues handing run command fw ctl multik prioq and select the "On" option from the menu that appears. A reboot will be