While the policy layers below are also considered part of the Access Control policy, they will not be covered in this chapter; some of them will be covered later:

+   * Mobile Access Blade (not covered)
+   * Quality of Service (discussed in Chapter 12)
+   * Desktop Security (not covered)
+   * Data Loss Prevention (not covered)

Due to their heavy impact on how traffic can be (or not be) potentially accelerated by SecureXL, optimization of Threat Prevention policies is covered in Chapter 10. Threat Prevention consists of the IPS, Anti-Bot, Anti-Virus, Threat Emulation and Threat Extraction features.

Optimization of HTTPS Inspection and its policy is covered in Chapter 11.

# Firewall Topology

Before we even start to look at specific policies, it is critical to make sure that your firewall topology is completely and correctly defined on your firewall/cluster object.

Failure to ensure that this configuration is correct will cause big problems later and make achieving reasonable firewall performance nearly impossible. Specifically, your firewall's topology configuration will heavily impact policies that utilize the built-in object "Internet", and those that make reference to DMZ networks. An incorrect or incomplete firewall topology configuration will cause huge amounts of traffic to be improperly processed by many different firewall features, thus making even LAN to LAN communication through the firewall unbearably slow.

In the SmartConsole open your firewall/cluster object for editing and select Network Management: