Separating AP server and DB server into two machines increases the efficiency of system. Relational database management system (RDBMS) used in the DB server generates a lot of CPU loading when application programs access database in burst. If AP and DB are stored in one machine, the CPU may not have enough capability to handle the heavy burden from application processing and database access. Finally, the response time increases and the machine crashed while burst traffic occurs. Thus, AP server and database server are put on different virtual machines (VMs) and connected with each other through MySQL access.

Whenever loading of the AP server is high, we can add several new AP servers to construct a load balance architecture. An additional load-balancing gateway is required to distribute network traffic automatically to each AP server.

![](bbox=[0.22, 0.28, 0.78, 0.43])

Fig. 4. Mainframe architecture

Fig. 5 provides more detailed architecture of portal. The items listed in the portion of application service are the main functions for front-end and rear-end platform. The programs for these application Services are executed on under CentOS which is installed in VMware.

# 3.1 Multi-tenancy Technology

Multi-tenancy technology is used in new portal system to serve and manage massive partner schools. In this portal, many tenancies (i.e., partner schools) use the same system and programs under a well-designed mechanism to maintain the resources carefully to avoid data conflict. Multi-tenancy technology can make sure the isolation of tenancies’ data. Such that each partner school owns its privacy data and can prevent data-leakage from other partner schools even they are all login the same portal.

# 3.2 Single Sign On (SSO)

Centralized authorization control handles the access authorization for all members. Different members have different limits of authority, and thus they need to be decided to have the capability to active some application services or not. Every time member wants to active a new service, he/she needs to use password to get the authority for