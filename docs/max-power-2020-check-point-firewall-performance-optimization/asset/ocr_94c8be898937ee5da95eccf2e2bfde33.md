which "fear" IP address to hide a particular internal host behind depends on that host's IP address. So for example if we are using 192.168.1.0/24 internally and hiding behind 203.0.113.17-203.0.113.120, internal host 192.168.1.3 might draw 203.0.113.18 for all its connections while 192.168.1.134 might draw 203.0.113.20 for all its connections. The "fear" hiding address associated to an internal IP will never change (unless the "fear" IP range itself changes). This address allocation behavior is briefly mentioned here: sk105302: Traffic NATed behind an Address Range object is always NATed behind the same IP address.

Here is a screenshot showing the main elements of a "many-to-fewer" Hide NAT configuration:

![](bbox=[0.23, 0.36, 0.87, 0.83])

# Figure 8-112: Many to Fewer Hide NAT Setup Example