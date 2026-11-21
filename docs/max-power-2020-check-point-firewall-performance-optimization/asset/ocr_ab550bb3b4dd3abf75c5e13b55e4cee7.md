```
fw ctl set int sim_anti_spoofing_enabled 0 -a
```

# The Special Object “Internet”

Proper use of the object “Internet” in your APCL/URLF policy layers is one of the most important weapons in your arsenal for policy optimization, but only if the firewall’s topology is completely and correctly defined as covered in the last section. Typically the object “Internet” is applied in the Destination of an APCL/URLF rule like this:

![](bbox=[0.21, 0.33, 0.86, 0.7])

Figure 8-90: Object “Internet” in R80+ Management

Here is the type of traffic object “Internet” will match, note that only one element of the following list need to be true (i.e. the matching condition associated with this list is an “OR” not an “AND”):

+   - Traffic whose routing destination is via an interface explicitly defined in the firewall’s topology as “External”