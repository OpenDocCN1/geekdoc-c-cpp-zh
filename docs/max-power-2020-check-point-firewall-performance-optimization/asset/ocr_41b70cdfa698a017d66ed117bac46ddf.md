# Threat Prevention Policy Tuning: Key Points

+   - IPS and TP enforcement can be disabled “on the fly” for performance testing.
+   - Use of the IPS and Threat Prevention features is the most common reason that traffic cannot be exclusively handled in the Accelerated Path by SecureXL
+   - IPS Performance Impact rankings directly indicate to what degree traffic can be accelerated by SecureXL.
+   - For purposes of tuning there are four IPS-related types of protections; IPS ThreatCloud protections, Core Activations, Inspection Settings, and Geo Policy.
+   - Avoid using a TP policy action of “Detect”, use Prevent or Inactive instead.
+   - Do not enable the IPS Bypass Under Load feature.
+   - Avoid using “Any” in the Protected Scope column of the Threat Prevention policy if possible.
+   - Threat Prevention profiles contain a myriad of performance related-settings for the various Threat Prevention blades.
+   - Firewall Worker CPU load can be dramatically lowered by “null” Threat Prevention profiles; exceptions are more precise but save very little CPU overhead.