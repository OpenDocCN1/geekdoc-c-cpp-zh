# PROGRAMMING WMI SUPPORT

This chapter covers the importance of using the Windows Management Instrumentation (WMI) in the development and utilization of a device driver.

By making your driver a Windows Management Instrumentation (WMI) provider, you can

+   - Make custom data available to WMI consumers.
+   - Permit WMI consumers to configure a device through a standard interface rather than a custom control panel application.
+   - Notify WMI consumers of driver-defined events without requiring the consumer to poll or send IRPs.
+   - Reduce driver overhead by collection and sending only requested data to a single destination.
+   - Annotate data and event blocks with descriptive driver-defined class names and optional descriptions that WMI clients can enumerate and display to users.

# 11.1 WMI Architecture

To support WMI, your driver registers as a WMI provider. A WMI provider is a Win32 dynamic-link library (DLL) that handles WMI requests and supplies WMI instrumentation data.

After your driver is registered as a WMI provider, WMI consumers then request data or invoke methods exposed by providers.

Query requests travel from user mode consumers down to WMI kernel mode service, which in turn send IRP requests to your driver.

For instance, when a WMI client requests a given data block, the WMI kernel component sends a query request to the driver to retrieve or set data. Figure 11.1 shows this data flow.