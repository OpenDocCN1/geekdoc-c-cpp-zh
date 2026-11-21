# SmartView Historical Report Graphs

Included for completeness is the little-known capability of the SmartView Monitor GUI to provide historical network & CPU activity reports. While the available granularity of these reports falls off considerably after 24 hours has passed, they can be useful to establish visual trends over a long period of time such as firewall CPU utilization and network activity. There are a couple of prerequisites that must be met for these SmartView Monitor reports to be available:

+   - The Security Management Server must have a Monitoring blade (CPSB-MNTR) license present.
+   - The “Monitoring” checkbox must be set on the firewall object for which you want to run the reports (and policy must have then been installed to the firewall) so it can commence gathering the needed statistics.
+   - On the “Monitoring software blade” screen of the firewall object, make sure all checkboxes are selected to maximize the amount of historical data available. (Note that this screen will not be present at all unless the “Monitoring” checkbox is set on the firewall object)