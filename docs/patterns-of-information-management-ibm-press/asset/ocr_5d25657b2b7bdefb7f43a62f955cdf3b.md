# Known Uses

Information probes represent sensors, diagnostics tracing, monitoring probes, and other devices that generate information about the internal workings of an information process or information node.

The Common Base Event standard provides a comprehensive view of the type of information that should be emitted from an information probe:
http://www.eclipse.org/ttp/platform/documents/resources/cbe101spec/CommonBaseEvent_SituationData_V1.0.1.pdf

In particular, it describes the following situation types that cover most of the situations that a probe could report on:

+   • Start Situation—A component (such as an information node, information process, information service, or information trigger) is starting.
+   • Stop Situation—A component is stopping.
+   • Connect Situation—A component has connected to another. This means an information request has completed and the information guards in place have allowed the request.
+   • Configure Situation—A configuration has changed for a component.
+   • Request Situation—An information request has completed, either successfully or not.
+   • Feature Situation—An information process (or group of related information processes) is available, or no longer available.
+   • Dependency Situation—A component's dependency has either been met, or not.
+   • Create Situation—Something has been created, such as an information entry.
+   • Destroy Situation—Something has been deleted.
+   • Report Situation—A component is making a report about its current state or a subcomponent's state. This could be PERFORMANCE, SECURITY, HEARTBEAT, STATUS, TRACE, DEBUG, or LOG.
+   • Available Situation—A component has completed its initialization and is available for work.
+   • Other Situation—Something else.

# Related Patterns

An information probe may use an INFORMATION EVENT STORE to record the events it detects.

The INFORMATION MONITORING information solution pattern illustrates the use of information probes.

The CONSOLIDATING INFORMATION SUPPLY CHAIN pattern describes how to bring information from the information probes into a monitoring application.