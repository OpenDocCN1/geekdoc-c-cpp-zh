# Active Streaming, Process Space “Trips” & HTTPS Inspection: Key Points

+   - Active Streaming acts as a transparent proxy for connections in the CPASXL path, and induces significantly higher CPU overhead than the PSLXL or SXL paths.
+   - On an already overloaded firewall, situations requiring active streaming and/or a process space trip are likely to cause noticeable levels of delay.
+   - Some firewall functions are implemented in processes for one or more of the following reasons: to ensure firewall stability, to handle situations that require waiting for a response from external server, and/or because they are newly implemented features.
+   - The *rad* process is critical to the proper functioning of numerous blades; slow or unreachable DNS servers configured on the firewall can cause noticeable delays for user traffic.
+   - Traffic subject to HTTPS Inspection is always handled in the Active Streaming path (CPASXL).
+   - For performance reasons, it is very important to have an explicit cleanup rule at the bottom of the HTTPS Inspection policy matching all remaining traffic with an action of Bypass.
+   - Never use the service “Any” in an HTTPS Inspection policy.
+   - Make sure the AES-NI processor extensions are supported and use `cipher_util` to prefer the most efficient cipher suites first.
+   - Ideally no more than 10% of traffic should be handled in the F2F or CPASXL paths on a firewall.