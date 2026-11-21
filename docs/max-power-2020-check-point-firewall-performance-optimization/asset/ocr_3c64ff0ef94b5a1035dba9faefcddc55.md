# # Conventions

This book assumes you are using the Gaia 3.10 operating system on your firewall; Gaia kernel 2.6.18 was covered in the second edition of Max Power. While many of the counters and other information we wish to examine can be obtained through the clish command shell, in general we will examine these parameters using expert mode commands via the bash shell.

As far as firewall hardware, the commands presented in this book will apply on Check Point appliance series 2200-26000 inclusive as well as “bare metal” (i.e. non-virtualized) open hardware firewalls. The optimization steps in this book do not specifically apply to the following, but the overall principles presented should still prove relevant most of the time:

+   - Azure/AWS/VSEC/Cloudguard IaaS Deployments
+   - Crossbeam
+   - Embedded Gaia 600-1700 Series
+   - LTE/GX
+   - Nokia IP Appliances Running IPSO
+   - Sofaware/Edge Appliances
+   - 41000-64000 Models & Maestro
+   - VSX

For VSX tuning principles, Kaspars Ziebarths authored an excellent presentation presented at CPX360 Vienna 2019 titled “VSX Performance Optimization”. It can be accessed here: https://community.checkpoint.com/docs/DOC-3730.

Although now somewhat dated, Michael Endrizzi created a free course covering VSX tuning that is very detailed and informative. It can be accessed at this link: https://drezman.wordpress.com/2015/01/24/corexl-training-youll-love-the-price.

SecureKnowledge (SK) articles are referenced throughout the book that can be consulted for more information. In every case the SK number (i.e. sk131241) will be provided as well as the title of the SK. These SK articles can most definitely be removed, revamped or combined together by Check Point as their support site evolves.