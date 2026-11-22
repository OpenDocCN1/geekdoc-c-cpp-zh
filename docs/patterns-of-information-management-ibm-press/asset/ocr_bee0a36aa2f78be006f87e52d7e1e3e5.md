# Information Probe Patterns

The information probe patterns cover how an information supply chain and its supporting infrastructure can be monitored. The parts of an information supply chain are distributed and heterogeneous. Monitoring is achieved by adding information probes throughout the infrastructure to monitor the activity (or lack of activity) at a particular point and writing information events to local information collections.

An information probe can be monitoring:

+   - All activity
+   - Unexpected situations

The information events can be read either (1) through a local user interface, or (2) through a remote information service, and/or (3) they are consolidated and sent to a central monitoring information node.

The generic information probe pattern is shown first in Table 8.5 and followed by summaries of more specialist probes.

# Table 8.5 Information Probe Pattern Summary

| Icon | Pattern Name | Problem | Solution |
|---|---|---|---|
| [Trapezoid Icon] | INFORMATION PROBE | The operation of an information supply chain needs to be monitored to ensure it is working properly. | Insert probes into key points in the information supply chain to gather measurements for further analysis. |

# Information Probe

# Context

An information centric organization is concerned with the efficient and accurate use of information.

# Problem

The operation of an information supply chain needs to be monitored to ensure it is working properly.

# Example

MCHS Trading wants to be sure that its information supply chains are working properly. For example, it wants to know that orders are being fulfilled on time, that its product descriptions are correct, and that its customer information is up to date. How does MCHS Trading achieve this?