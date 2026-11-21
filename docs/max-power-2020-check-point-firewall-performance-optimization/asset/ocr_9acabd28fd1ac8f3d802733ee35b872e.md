+   - General Properties
+   - Cluster Members
+   - ClusterXL and VRRP
+   - Network Management
+   - NAT
+   - HTTPS Inspection
+   - HTTP/HTTPS Proxy
+   - Platform Portal
+   - IPSec VPN
+   - VPN Clients
+   - Logs
+     - Local Storage
+     - Additional Logging
+   - Policy
+   - Optimizations
+   - Hit Count
+   - Other

Log Forwarding Settings
Forward log files to Log Server:
Log forwarding schedule:
Log Files
Create a new log file when the current file is larger than: 1000
Create a new log file on scheduled times:
Advanced Settings
When disk space is below: 100 MBytes, stop logging.
Reset all connections when logs are not saved.
Update Account Log every 3600 Seconds
Turn on QoS Logging
Detect new Linux LXC application names
Include TCP state information: Never
Never
When connection closed ungracefully
When connection closed
When connection state change

# Figure 8-120: Enabling TCP State Logging from the SmartConsole

This feature is useful for troubleshooting intermittently hung or timed out connections that degrade application performance. If you’d like to obtain more information about the live contents of the firewall’s connections table in a human readable format, including the current values of the connection idle timers, try the fw ctl conntab command: