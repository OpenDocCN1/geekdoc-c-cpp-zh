
Question: Are all network interfaces of all cluster members reporting a consistent “UP” state?

Answer: Run cphaprob -a if from all members of the cluster, if any cluster interfaces are set up as a bond also run cphaprob show_bond:

```
[Expert@GW1:0]# cphaprob -a if

CCP mode: Manual (Unicast)
Required interfaces: 5
Required secured interfaces: 1

Interface Name:         Status:

eth0                    UP
eth1                    UP
eth2   (S)              UP
eth3                    UP
eth4                    UP

S - sync, LM - link monitor, HA/LS - bond type

Virtual cluster interfaces: 4

eth0                    192.168.11.1
eth1                    10.1.1.1
eth3                    203.0.113.1
eth4                    192.168.12.1
```

Figure 5-55: Checking Cluster Interfaces Status with cphaprob -a if

Hopefully all regular and bonded interfaces on both members are showing an “UP” state. If not you may want to investigate why; it could be that a displayed interface is unplugged or no longer used. If that is the case removing it from the Gateway Cluster object’s topology in the SmartConsole is highly recommended, but only if you have verified the interface is no longer needed! If one or more interfaces seems to be flapping up and down constantly, it is probably related to the CCP transmission mode which is covered later in this chapter.

For further cluster interface troubleshooting procedures see: sk114804: Critical Device "Interface Active Check" on ClusterXL Member reports its state as "problem" and sk117747: Output of "cphaprob -a if" command shows one of the cluster interfaces as "Disconnected" and sk129672: ClusterXL Bond interface is in "down" state, while CCP works properly.

Question: Is the cluster stable and not failing over constantly?
Answer: Run the following commands on all cluster members: cphaprob show_failover and clish command show routed cluster-state-detailed. These commands will show a brief history of cluster failures and why they occurred. Hopefully you aren't seeing constant failovers; we will cover common situations that can cause cluster state flaps later in this chapter. For more information about interpreting the output of these commands see: sk137472: How to view failover history of ClusterXL members.

## The Magic MAC/Global Cluster ID

There is one situation you might see in a misconfigured cluster that is worth mentioning here however, as it can be so perplexing. When running the cphaprob state command on all cluster members, both cluster members report they are the only cluster member present (i.e. the cluster members cannot "see" each other at all) and both of them also report they are "active"! How the heck can such a "split-brain" situation occur when setting up a new ClusterXL cluster?

This problem is related to the so-called "Magic MAC address" (yes that was its original name!), but it is now referred to as the "Cluster Global ID". The Global Cluster ID value can be checked on each of the cluster members with the cphaconf cluster_id get command. A matching Global Cluster ID is automatically calculated for all cluster members through a process called "Automatic MAC Magic".

This relatively new feature is designed to prevent conflicts with other existing firewall clusters on the same network. The status of this new feature (including the automatically calculated Global Cluster ID value) can be verified with the `cphaprob mmagic` command which should report a “stable” state. The status can also be checked from the `cpview` tool on the firewall under “Advanced...ClusterXL”. One other situation that can sometimes cause both members to inappropriately go active Secure XL being enabled on one member but disabled on the other, see: sk121753: Both ClusterXL High Availability members are Active.

## CCP: Multicast vs. Broadcast vs. Unicast & Interface Flaps

Next we will determine the transport mode of the Cluster Control Protocol (CCP) used by all cluster members on UDP port 8116, as this can be a frequent source of cluster flaps which can impact performance. The overall default setting for the CCP transport mode is “Automatic”, which means that ClusterXL will try to automatically set the most efficient CCP transport mode on a per-interface basis.

Question: What transport mode is CCP using on both cluster members? Answer: Run the command `cphaprob -a if` on all cluster members. Next to “CCP Mode”, one of the following terms will indicate the current CCP transport mode for the cluster member:

- multicast – The default mode in most situations; CCP traffic is forwarded by the local switch only to the other switchports where other ClusterXL members are attached. Not all switches forward the CCP traffic transmitted in this mode properly, which can result in interface flaps.
- broadcast – CCP updates are sent to the broadcast MAC address, and are flooded to all ports in the same VLAN by the switch, slightly reducing overall network performance.
- unicast – A new mode introduced in R80.20 that can only be employed by 2-member clusters to avoid the various pitfalls of the multicast & broadcast modes.

Question: When I ran the cphaprob state and cphaprob -a if commands earlier, I saw constant messages about interfaces in the cluster flapping up and down, with spurious failovers and degraded performance. What is wrong?

Answer: First off, check for a nonzero carrier value for the interface(s) reported to be flapping using the ifconfig command first, to ensure the NIC hardware itself is not changing link state because of a loose network cable or other physical issue.

If the interface is found to be stable and not losing link integrity, the switch attached to the firewall on that interface may not be reliably forwarding the cluster member's Cluster Control Protocol (CCP) traffic due to its multicast nature. As a result, the firewalls occasionally lose contact with each other and declare the interface between them to be “down”, even though the physical interface itself is up, and general network connectivity between the two cluster members is actually fine on the “down” interface.

If you have only 2 nodes in your ClusterXL HA cluster (which is quite typical) the default CCP transport mode for all interfaces starting with fresh loads of R80.20+ is unicast, which is the most efficient form of CCP and should not cause interface flaps at all. However if your firewall was upgraded from R80.10 or earlier where the default transport mode was multicast, the CCP transport mode will be left set at multicast after the upgrade to R80.20+ is complete.

If you determined earlier that the CCP transport mode is multicast and you are sure that there are only two members in your ClusterXL HA cluster, it is recommended to force the CCP mode unicast on all cluster member interfaces with the command **cphaconf set_ccp unicast**. This command is safe to run during production, takes effect immediately, and is persistent across reboots.

If you have more than 2 members in the cluster, or multicast mode must be employed for some other reason, the switch may need to have IGMP Snooping configured to handle multicast CCP traffic reliably. In addition some devices such as the Cisco Nexus 7000 will arbitrarily drop multicast traffic that uses a multicast MAC address, but does not also use a “traditional” Class D multicast IP address (224.0.0.0-239.255.255.255) as well, which is the default behavior for ClusterXL. This will cause interface flaps and constant cluster failovers. See the following SK to change this behavior: sk115142: Switch drops Check Point CCP packets when CCP is working in multicast mode.

As a last resort, the command `cphaconf set_ccp broadcast` can be executed on both cluster members to permanently change CCP transport mode from multicast to broadcast on all cluster interfaces. Note that setting CCP to broadcast is the least efficient CCP mode, and will substantially increase the amount of switch-flooded broadcast network traffic on all clustered firewall interfaces, which should be avoided unless absolutely necessary. See sk20576: How to set ClusterXL Control Protocol (CCP) in Broadcast / Multicast mode in ClusterXL for more information.

In addition if you have a large number of separate Check Point clusters on the same VLAN with each other, and the CCP transport mode has been forced to broadcast on all of them, it can cause persistently high CPU load on all clusters as they attempt to improperly inspect each other’s stream of CCP packets. See this SK for more details and a workaround: sk132672: High CPU on ClusterXL due to inspection of CCP packets.

In addition to using `cphaprob state`, you can examine more historical failover information which is logged as “Control” events in the traffic logs visible on the Logs & Monitor tab of SmartConsole. Use log filter “type:Control” to isolate failover-related log messages for viewing. If you still can’t figure out why your cluster is randomly failing over, or can’t make sense of ClusterXL-related error messages you are seeing, these resources should be helpful: sk56202: How to troubleshoot failovers in ClusterXL and sk62570: How to troubleshoot failovers in ClusterXL - Advanced Guide and sk125152: ClusterXL Error Messages.

## Sync Network Health Check

Once the basic health & stability of the cluster has been established, we move on to the state synchronization network which can be the cause of numerous cluster performance issues.

**Question:** My firewall cluster is stable, but consuming huge amounts of CPU and overall performance is sluggish. Is my state synchronization network healthy?
**Answer:** The sync network between the clustered firewalls is assumed to be quick and relatively error-free by the firewall’s cluster state synchronization code. Sync
