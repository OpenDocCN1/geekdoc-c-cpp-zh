# Big Game Hunting: Elephant Flows & DoS Attacks Key Points

+   - Elephant flows are single connections that carry very large amounts of data at LAN speeds that can top 1Gbps.
+   - Check Point calls elephant flows “heavy connections” in their documentation.
+   - The state of USFW on your firewall will dramatically affect the elephant flow detection and remediation tools that are available.
+   - Priority Queues can be used to ensure “mice” connections are not stomped by elephant flows located on the same Firewall Worker instance.
+   - The fast_accel feature can be employed to force SecureXL acceleration of elephant flows with known attributes.
+   - Network quotas via fw sam_policy add quota and the QoS blade can also be effective remediation strategies for elephant flows.
+   - The SecureXL-based Rate Limiting capabilities of the fw sam_policy add quota command are quite extensive, and should always be used instead of the IPS Signature “Network Quota”.
+   - The SecureXL Blacklist feature is the most efficient way to drop all traffic from an offending IP address.
+   - Aggressive Aging, SYN Defender, Drop Optimization, and the SecureXL “Penalty Box” become active when certain thresholds are met, can be used to help mitigate the effects of DoS attacks.
+   - Management Data Plane Separation can be enabled to ensure reliable management of the firewall even during a crippling DoS attack.