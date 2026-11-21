Inspection Settings is now part of the Access Control policy layers and no longer part of IPS/Threat Prevention in R80+ management. They perform protocol inspection that is inherent in the gateway's stateful inspection process. Inspection Settings have their own set of profiles that are separate from the TP profiles and Core Activations profiles. They have the following attributes:

+   - Inspection Settings are part of the Access Control policy layers, so if any changes are made to them, the Access Policy needs to be installed to the firewall.
+   - Similarly to Core Activations, all Inspection Settings are included with a new software release, and are not updated via IPS Updates from the Check Point ThreatCloud.
+   - Inspection Settings Exceptions are specified separately from Threat Prevention Exceptions, so the main Threat Prevention Global exceptions DO NOT apply.
+   - One, some, or all Inspection Settings signatures can be specified in a single Inspection Setting Exception rule for an R80.10+ gateway. The exception must be added to the Inspection Settings screen of the Access Control policy, not Threat Prevention.
+   - Each gateway has exactly one Inspection Settings Profile assigned to it.

Geo Policy used to be part of the IPS feature in R77.30 and earlier, but is now part of the Access Control policy in R80+ management, and was covered previously in Chapter 8 alongside the new GEO Updatable Objects.

# IPS Basics: Protection Performance Impact Rankings & Profiles

Regardless of whether the protection you are working with is an IPS ThreatCloud Protection, Core Activation, or Inspection Setting, they all have one thing in common: Check Point provides a ranking that indicates the relative performance impact that activating that protection will cause on your firewall. No attribute is more important than this “Performance Impact” ranking when it comes to implementing effective tuning. Profiles such as “Optimized” (also called “Default Inspection”) and “Strict” (also called