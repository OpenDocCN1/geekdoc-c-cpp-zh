In the IPS layer shown above the Source, Destination and Services field are not editable, and must be left set to “Any” at all times! The IPS layer is just a glorified way to assign a single IPS Profile to a gateway for all traffic.

This one screenshot summarizes why you should get your firewalls out of the IPS layer (if they are using R80.10+) and into the main Threat Prevention policy layers. Lots of optimization strategies possible! Simply remove the rule for your firewall from the IPS layer, and enable IPS on whatever profile(s) you are using for the other four Threat Prevention blades in the main TP policy!

# IPS: Miscellaneous Topics

You’ve reached this part of the chapter and executed all the IPS optimization techniques, yet the acceleration rates for traffic traversing the firewall (as displayed by fwaccel stats –s) is still stubbornly low. When you disable IPS as mentioned at the start of this chapter, overall CPU load still drops dramatically and your tuning efforts so far seem to all be for naught!

IPS inspection can be completely bypassed and traffic made eligible for full acceleration using the “null” profile technique detailed later in this chapter, but let’s not go there quite yet. There are still a few tricks up our sleeve.

# Don’t Even Think About It: IPS Bypass Under Load

This controversial feature will automatically disable all IPS inspection completely (essentially running the ips off command) when certain firewall memory and CPU consumption thresholds are exceeded, and re–enable IPS inspection when consumption falls back to a reasonable level. Note that all it takes is for ONE Firewall Worker instance to reach the threshold for IPS enforcement to be disabled on ALL Firewall Worker instances FOR THE ENTIRE FIREWALL.

Unfortunately in today’s world of elephant flows/heavy connections (covered in Chapter 12), the chances of at least one Firewall Worker instance always being over the defined thresholds is quite high. The real-world result: IPS is completely