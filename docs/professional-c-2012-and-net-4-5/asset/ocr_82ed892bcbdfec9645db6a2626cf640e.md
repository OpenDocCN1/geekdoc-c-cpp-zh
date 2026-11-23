For custom event logging, you can use classes from the System.Diagnostics namespace.

# Event-Logging Architecture

Event log information is stored in several log files. The most important ones are application, security, and system. Looking at the registry configuration of the event log service, you will notice several entries under HKEY_LOCAL_MACHINE\System.CurrentControlSet\Services\Eventlog with configurations pointing to the specific files. The system log file is used by system and device drivers. Applications and services operating systems uses the security log. The security log is a read-only log for applications. The auditing feature of the operating system uses the security log. Every application can also create a custom category and write event log entries there, such as Media Center.

You can read these events by using the Event Viewer administrative tool. To open it directly from the Server Explorer of Visual Studio, right-click the Event Logs item and select the Launch Event Viewer entry from the context menu. The Event Viewer dialog is shown in Figure 20-6.

![](bbox=[0.14, 0.34, 0.81, 0.67])

The event log contains the following information:

+   > Type — The main types are Information, Warning, or Error. Information is an infrequently used type that denotes a successful operation; Warning denotes a problem that is not immediately significant; and Error denotes a major problem. Additional types are FailureAudit and SuccessAudit, but these types are used only for the security log.
+   > Date — Date and Time show the day and time that the event occurred.
+   > Source — The Source is the name of the software that logs the event. The source for the application log is configured in the following registry key:

```
HKEY_LOCAL_MACHINE\System.CurrentControlSet\Services\EventLog\ Application|ApplicationName
```