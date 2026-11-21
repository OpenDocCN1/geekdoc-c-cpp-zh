example the service FTP is commonly cited as “disabling acceleration”. This does *not* mean that use of the FTP service in a rule will disable templating of all subsequent rules beneath it; it simply means that the individual FTP connection itself can be templated, and will always incur a full security policy rulebase lookup in the Firewall Path. Subsequent rules beneath the rule referencing the FTP service can still be templated. What other types of connections cannot be individually templated?

+   - VPN traffic cannot be individually templated. Connections that are encrypting into a VPN tunnel outbound, or decrypting from a VPN tunnel inbound, are not eligible for Session Rate Acceleration via Accept Templates.
+   - Complex connections (FTP, H323, SQL, FTP, etc.) cannot be individually templated. “Complex Connections” are generally defined as protocols that dynamically open data ports on the fly.
+   - Non-TCP and Non-UDP traffic (including ICMP & GRE traffic) cannot be individually templated. Only TCP connections and UDP traffic are eligible for templating.

Once again, the presence of these situations in your security policy rulebase does not inhibit templating of subsequent rules; it just precludes the use of templating for these individual connections.

# Network Policy Layer Recommendations

The policy tuning recommendations provided in the chapter thus far were general in nature and applied to all Access Control policy layers. In this section we will mainly focus on specific recommendations for the Network Policy Layer, which matches connections primarily by IP addresses and port numbers.

+   1. If using Ordered layers in R80+ management, try to drop as much traffic as possible based on Security Zones, IP addresses and port numbers in the Network policy layer which is always evaluated first. If using Unified/Inline