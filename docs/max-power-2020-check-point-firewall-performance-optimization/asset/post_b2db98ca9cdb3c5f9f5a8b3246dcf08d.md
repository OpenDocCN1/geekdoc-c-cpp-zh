
**fw sam_policy** than the IPS signature "Network Quota" which if enabled will kill practically all acceleration in the firewall.

Our stated goal of 50% idle on all CPU cores during the firewall's busiest period, and an RX-DRP rate <0.1% goes a long way towards increasing the firewall's resistance to a Denial of Service (DoS) attack, by ensuring a large amount of processing "headroom" is available. Features listed in this chapter can help significantly increase the firewall's resistance to a DoS attack even further.

For the latest Check Point firewall DoS mitigation strategies, see sk112241: Best Practices - DDoS attacks on Check Point Security Gateway.

## Aggressive Aging

A good starting point for the real world is to ensure that “Aggressive Aging” is enabled on your firewall at all times. On R80.10+ firewalls, Aggressive Aging has been separated from the IPS blade and is part of the Inspection Settings component of the Access Control policy layers as shown here:

- Access Control
- Policy
- NAT
- Threat Prevention
- Policy
- IPS
- Standard Threat Prevention
- Exceptions
- Shared Policies
- Geo Policy
- HTTPS Inspection
- Inspection Settings

| Settings | Performance Impact | Default Inspect |
|---|---|---|
| Aggressive Aging | | Drop |
| ASQL Only Request | | Inactive |
| ASQL Only Benign | | Inactive |

### Aggressive Aging

| Profile | Action | Track | Capture Packets |
|---|---|---|---|
| Default Inspection | Drop | Log | no |
| Recommended Inspection | Drop | Log | no |

- Connection table approaches its limit by (%): 80
- Memory consumption approaches the gateway's capacity by (%)
- Both the Connections table and Memory Consumption exceed the specific threshold

Figure 12-169: Aggressive Aging Setup Options

If Aggressive Aging is enabled, by default if the amount of RAM consumption and connections table capacity reaches 80% on the firewall, the oldest idle connections in the firewall's connections table will be expired early in an attempt to keep the firewall from running out of free RAM memory or connection table capacity. Should the firewall run out of either of these resources, new connections attempting to start through the firewall will be dropped, and overall firewall performance will suffer. Aggressive Aging will be logged by default. Whenever a threshold is exceeded and Aggressive Aging becomes active, messages such as **FW-1: Capacity Problem detected: Connections Table/Memory Consumption has exceeded XX%** will be written to the firewall's syslog and appear in the firewall's traffic logs viewable in the SmartConsole GUI.

This feature can be a great “canary in the coal mine” notification that your firewall is suddenly approaching its capacity limits due to an unexpectedly large amount of legitimate connections, or the commencement of a DoS attack that may necessitate enabling some of the other features listed below, depending on the nature and scope of the attack. In Chapter 13 this will be one of the proactive alerts we will set up to notify you that all is not well on the firewall, and you should stop what you are doing and take a look at what is happening.

## SecureXL and SYN Flood Attacks/Accelerated SYN Defender

Although an IPS Protection/Inspection Setting for defending against so-called “SYN floods” has been around since at least version R70, it was rarely enabled in R80.10 and earlier due to one simple fact: All traffic subject to the Syn Attack signature could not be accelerated at all, and would always go F2F; as such the protection was assigned a “Critical” Performance Impact. While the Syn Attack Inspection Setting is still currently assigned a Performance Impact of “Critical”, I’m pleased to report that on R80.20 and later firewalls the Syn Attack protection is now completely implemented within SecureXL and called “Accelerated SYN Defender”, and will no longer automatically force all traffic F2F if enabled on your firewall. The command **fwaccel synatk** is used to view and configure this new SecureXL-based capability.

Should you be facing a confirmed SYN Flood attack, enabling the Syn Attack Inspection Setting signature to protect your servers is now a realistic option. For more information about this welcome change see: **sk120476: Important changes in IPS "SYN Attack" (SYN Defender) protection for R80.20 and above.**

## SecureXL Blacklist

In some situations you may want to “blacklist” an IP address and have all its traffic efficiently dropped by SecureXL, until you manually remove it. Using the SecureXL Blacklist is by far the most efficient way to drop all traffic from a single IP address. Introduced in R80.20 as more or less a replacement for manually added drop templates is the fwaccel dos blacklist command:

```
[Expert@FW:0]# fwaccel dos blacklist
Missing arguments
Usage: fwaccel dos blacklist CMD [CMD...]
```

Interface to the IP blacklist in SecureXL.

Commands:
- -a addr - Add IPs to the blacklist
- -d addr - Delete IPs from the blacklist
- -s - Show the blacklist
- -F - Flush all IPs from the blacklist

Figure 12-170: SecureXL DoS Blacklist Options

Additions to the blacklist take effect immediately but will not survive a reboot. Enforcement of existing blacklists can be toggled in real-time with the fwaccel dos config set --disable-blacklists and fwaccel dos config set --enable-blacklists commands.

## Drop Templates & Drop Optimization

Drop Templates were introduced in R70 as a technique to directly insert “fast drop” rules into the Accelerated Path to more quickly & efficiently discard offending traffic; these “fast drop” rules have absolutely nothing to do with the main Security Policy’s rules visible in the SmartConsole. Unless Drop Templates are in use, only accepted traffic is able to be accelerated by SecureXL Session Rate Acceleration templates and avoid a rulebase lookup. Traffic that does not match an Accept Template will have to undergo a full Security Policy evaluation for the eventual drop to occur. This will of course incur far more CPU overhead than immediately dropping the traffic directly in the Accelerated Path instead. While drop templates are still a part of SecureXL, they can now be automatically propagated into SecureXL when certain thresholds are met.

When enabled on the firewall object in the SmartConsole, Drop Optimization utilizes various default thresholds that dictate when to start forming dynamically created Drop Templates, and when they should be automatically removed. Enabling Drop Optimization is performed on the firewall object here:

![](img/5214c9d373b0b50ce0e82c177e1d30e2_446_0.png)

Figure 12-171: Checkbox to Enable Drop Optimization on Firewall Object

When Drop Optimization is enabled, the default thresholds dictate that if more than 101 drops per second occur on an individual Firewall Worker instance, the feature activates. Drop Templates for the offending traffic are automatically formed and inserted into the SecureXL Acceleration Layer; drops begin occurring immediately in the Accelerated Path with no need to visit the Firewall Path for rule base lookups, thus saving valuable CPU resources on the Firewall Worker instances.

Once the overall number of drops declines to less than 20 per second (based on the default thresholds), the Drop Optimization feature deactivates and all the dynamically created Drop Templates created during this incident are removed from the Accelerated Path. Drops now occur once again in the Firewall Path, with full logging if specified in the Track column of the security policy rule matching and dropping the traffic.

So the inevitable question: Should you enable Drop Optimization on your firewall? It is not enabled by default (including in R80.30), and Drop Optimization should probably not be turned on in most environments even if your organization has confirmed it is suffering a DoS attack; the newer “Penalty Box” feature described in the next section
