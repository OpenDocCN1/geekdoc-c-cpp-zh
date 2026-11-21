# 354 Threat Prevention Policy Tuning

+   - A quantity of these Protections ship by default with a new release, and these default Protections can be further enhanced by updates from the Check Point ThreatCloud.
+   - Additional new Protections of this type can be acquired from the Check Point ThreatCloud by the IPS Update process.
+   - Exceptions can be added for one, some, or all of these types of Protections in a single operation or rule.
+   - Under R80+ management, if changes are made to existing ThreatCloud Signatures or new ones are added, they can be made active on the gateway by:
+     - R77.XX firewall: Install the Access Control Policy
+     - R80.10+ firewall: Install the Threat Prevention Policy

Core Activations (39 total) exist in a kind of “no–man’s land” between ThreatCloud Protections and Inspection Settings for technical reasons. They typically enforce protocol standards via a protocol parser. Core Activations are assigned to a firewall using a separate profile, that is NOT applied to a firewall in the TP/IPS policy layers. They have the following attributes:

+   - Instead of the typical Inactive/Prevent/Detect options for each Core Activation, “See Details...” appears instead
+   - Exceptions can only be added for a single Core Activation signature at a time, and the main Threat Prevention Global & Custom Exceptions DO NOT apply
+   - Core Activations ship with the product and are not modified or augmented by updates from the Check Point ThreatCloud
+   - Under R80+ management, if configuration changes are made to existing Core Activations, they can be made active on the gateway by:
+     - R77.XX gateway: Install the Access Control Policy
+     - R80.10+ gateway: Install the Access Control Policy (NOT Threat Prevention)
+   - Core Activations have a “shield with firewall” icon to designate their special status and will typically have an “Advanced” screen available where the Activation can be further tuned or adjusted.