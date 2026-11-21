| Enabled | Threshold | Operator | Value | Action |
|---|---|---|---|---|
| [ ] CPU usage | more than | 90% | alert | |
| [ ] Free disk space | less than | 15% | alert | |
| [x] Status connection | not | connected | alert | |
| [x] Firewall Policy | equal | not installed | alert | |
| [x] Firewall Policy install time | changed | | alert | |
| [x] Firewall Policy name | changed | | alert | |
| [x] Synchronization state | equal | not synchronized | alert | |
| [x] QoS Policy | equal | not installed | alert | |
| [x] QoS Policy install time | changed | | alert | |
| [x] QoS Policy name | changed | | alert | |

# Figure 13-183: SmartView Monitor Threshold Settings

These alerts can be globally configured for all firewalls or for individual ones. This setup can provide the “heads-up” you need to quickly log in to the firewall and begin troubleshooting during a performance-related incident.

Although not directly related to performance, I would highly recommend configuring the “Firewall Policy install time...changed” threshold with an email alert. This feature will send an email alert any time the firewall policy is reinstalled. Example: A colleague makes some big security policy changes, installs the policy to the firewall, and then (in true Murphy’s Law fashion) leaves for lunch and forgets their cell phone. You get a call from the help desk 10 minutes later concerning various issues that are now occurring, because of course any network problem is always the firewall’s fault. Wouldn’t it have