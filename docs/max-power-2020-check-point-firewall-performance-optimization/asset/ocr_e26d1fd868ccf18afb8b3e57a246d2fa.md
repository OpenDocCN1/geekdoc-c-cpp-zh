was introduced in version R80.30, and is described in sk138672: Management Data Plane Separation. This feature has two main components that can be enabled together or individually as desired:

+   - Routing Separation – The creation of a separate routing table and dedicated management-only network interface that is exclusively used for management traffic, and never for production traffic traversing the firewall. So even if the “main” production traffic routing table is misconfigured or experiencing a convergence issue in a dynamically-routed environment, routing of firewall management traffic is handled separately and remains unaffected.

+   - Resource Separation – The assignment of a dedicated core/CPU that is used exclusively for management functions, and is not assigned as a SND/IRQ or Firewall Worker instance. Thus even if massive DoS attacks completely overwhelm all SND/IRQ and Firewall worker instances, processing resources are still reserved for management functions which will be unaffected.

MDPS is not enabled by default. In the case of Resource Separation, the assignment of a dedicated processing core for management function means that one less core (and one less network interface) will be available to CoreXL for handling production traffic. Under no circumstances will the dedicated processing core be used to handle production traffic, even if it is completely idle, so some firewall processing power is potentially being “left on the table” if MDPS is enabled. So for example on an 8-core firewall with the default 2/6 CoreXL split, the split would need to be adjusted to 2/5.

Should MDPS be enabled on your firewall? This will be highly dependent on your network architecture and firewall location; here are the factors that should be taken into consideration:

+   - The firewall must have at least 8 physical cores to use MDPS
+   - The number of physical cores must match the total number of cores licensed for CoreXL; assigning the dedicated management core to an “unlicensed” core is not supported
+   - The firewall is located at a remote site, where “out of band” console-based management is not available