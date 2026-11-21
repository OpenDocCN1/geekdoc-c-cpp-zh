![](bbox=[0.152, 0.104, 0.918, 0.512])

# Figure 10-132: Excluding Bulk Email Users from Threat Extraction & Emulation

Ensure that Threat Emulation and Threat Extraction are not inspecting emails that are sent in bulk by automated processes such as calendar invites and other bulk emails. Defining these types of exceptions can substantially reduce the Threat Emulation and Threat Extraction overhead on the firewall when it is configured to scan emails.

# Testing Threat Prevention Policy & Profile Optimizations: CheckMe

A classic problem with Threat Prevention policies has always been how to test them, particularly after making major changes. The test virus EICAR and test malware WICAR are frequently employed for this purpose, but there is a much easier way provided by Check Point known as “CheckMe”. Simply visit http://www.cpcheckme.com from a web browser and start the assessment: