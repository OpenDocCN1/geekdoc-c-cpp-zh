On the contrary, IT technicians in the conventional approach manually browse logs data from different formats, and try to trace the traits for each problem instance. The process is very time-and-labor demanding and error-prone.

# 3.2 Case study

The following case is modified from a problem instance of an institution. The IT technician received a notification from the computer center of MOE Taiwan. There is one suspicious packet with source IP address163.22.18.32 attacked port 80 of a destination IP address 182.173.32.104 at 5:00 a.m. on April 7th, where the source IP belonged to that institution. Upon receiving the notification, the IT technician had to trace that packet to find its internal IP (it might be any campus devices or visitor’s portable device), its mac address, and its access points in the campus. After correctly locating the device and the access point, IT technician can take proper actions to reduce the threats and risks.

# 3.2.1 The conventional approach

Conventionally IT technicians store logs of Network Translation Table (NAT), switch’s logs, router’s and various servers’ logs in syslog-ng server or some other servers. They classify these data according to their sources, date or time, and network segment, and store them in their corresponding folders or files. Upon receiving a notification of attack event, they have to search the source IP address in NAT table to find the corresponding internal IP. Then they follow the trait to locate the corresponding ARP logs and search the possible MAC address of this suspicious internal IP. Finally, they, based on their knowledge of campus topology and corresponding devices, they locate the corresponding MAC-to-port tables, and search the corresponding access port of that suspicious MAC. This process is very time-and-labor intensive and error-prone. How much time it takes depends on the experience and knowledge of that technician; however, even an experienced IT technician might take several hours, when the topology is complicated and the logs distribute in several directories in several formats. It is very time exhausting.

# 3.2.2 Apply our new methodology on this case

For the same problem instance, we apply our new methodology using Splunk. Following is our process. After studying the problem instance, we know that NAT tables, ARP tables and MAC-to-port tables are required to solve this problem. During interview, we found that these logs are named by their date and stored in different directories, according to their sources. So we need to add these fields when we import these logs or forward these logs to indexers.

After accomplishing the above step, we program and test our search scenario as follows. The information given by the MOE was a suspicious packet with its date, time, source IP address, source port, destination IP, and destination port.

So the first trait we should find is to identify its corresponding internal IP address from the NAT logs, using the search scenario specified in Figure 3. Then following the trait, we use the source IP address to identify the corresponding MAC address in logs (the log from ARP tables), using the search scenario specified in in