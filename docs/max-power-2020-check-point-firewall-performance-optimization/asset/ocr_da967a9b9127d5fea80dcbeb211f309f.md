![](bbox=[0.163, 0.108, 0.903, 0.483])

# Figure 10-145: Threat Emulation Analysis Location

While emulation of suspect executables can potentially be performed somewhere other than the Check Point ThreatCloud, it can cause highly variable emulation performance to occur without careful tuning. If you choose to perform emulation locally, there are some limitations to be aware of:

+   1. By default if all the CPU cores allocated for emulation are more than 90% busy, no more emulation VMs will start until the average CPU load drops below that value, thus potentially causing a large backlog of emulation requests.
+   2. DO NOT check the “Disable static analysis” checkbox shown on the following page’s screenshot. Doing so will cause every single file encountered to be sent for emulation (even if it has been emulated previously), and should only be enabled in a lab environment or under the guidance of Check Point TAC.
+   3. By default the emulation VM processes are not allowed to consume more than 70% of the system’s total RAM. If there is not enough RAM available, startup of new emulation sessions will be delayed. A runaway memory leak in an unrelated