
- 4. Project assistants in partner universities can maintain the e-learning operation by usual checking through the portal.
- 5. Assistants and supervisors in the operating center or the MOE officer use Portal to get statistic reports and evaluate the partner university working status.

## 2.1 Execution Process of the Portal

The application processes of the Etutor Portal are shown in Fig. 2, which describes members how to attend the system how to get tutor services. Compared with the old system, the device requirement/management in the step 3 is a new function. The partner universities can ask MoE online to provide e-learning devices, including video camera, earphone, microphone and writing pad. In the step 4, the matching function in portal will make pairs for junior/senior study partners according to the studying requirements of junior partners. Therefore, the assistants can save a lot of time for partners matching.

New portal uses Lightweight Directory Access Protocol (LDAP) as login authentication mechanism and Secure Sockets Layer (SSL) for data encryption to make sure the data communication security of the system.

![](img/207b1156b3e1975e9436d1783250becc_697_0.png)

## 2.2 Tutoring Logbook

Senior study partners need to write tutoring logbook to record the condition of junior study partners as shown in Fig. 3. Supervisors can check the logbooks and give advice to senior study partners [8]. Supervisors also need to check the present condition of junior study partners, maintain the regulation and order in classroom, resolve the problems of devices and network.

In the old system, junior study partners just read the comment from senior study partners and supervisor. In fact, they want to join the discussion. Therefore, the new Etutor portal allowed junior study partners sending messages and join the discussion. Besides, we also provide another message mechanism (i.e., chat room) for private dialog between the junior study partner and the supervisor.

![](img/207b1156b3e1975e9436d1783250becc_698_0.png)

**Fig. 3.** Tutoring logbook function

## 2.3 Evaluation Function

Evaluation function is used to evaluate the KPI of Etutor project. New Etutor portal improves the evaluation function by providing a scoring mechanism for all online tutoring. Each partner school can create its own logbook in the portal. Daily and monthly reports are created from these logbooks and are reviewed by operation center and MOE. Of course, final reports can be generated for MOE to collect information from all partner universities.

## 3 Construction of Portal

New Etutor portal on MOE cloud uses 3 VMware guests, including one web application server (AP server), one master application database server (master DB) and one backup database server (slave DB) as shown in Fig. 4.

AP server handles the functions provided for web services, ex: generating a report. Application program runs in AP server and saves the related content (including text files, pictures, video, logbooks, etc.) in master DB. The concept of “DB Connection Pooling” is used in the system, and a connection is maintained between the process in AP server and the database in DB server before logout. This mechanism speeds up the database access because of no replicate login needed after successful accesses.

In addition, the technique of Real-Time Replication is used for such that the content in master DB is copied to the slave DB immediately. Also, the cluster structure composed of one master DB and one slave DB provides high availability and fault-tolerant since the standby slave DB may take over the work if the master DB fails. The technique also shortens suspend periods, meanwhile the system cannot provide service.

Separating AP server and DB server into two machines increases the efficiency of system. Relational database management system (RDBMS) used in the DB server generates a lot of CPU loading when application programs access database in burst. If AP and DB are stored in one machine, the CPU may not have enough capability to handle the heavy burden from application processing and database access. Finally, the response time increases and the machine crashed while burst traffic occurs. Thus, AP server and database server are put on different virtual machines (VMs) and connected with each other through MySQL access.

Whenever loading of the AP server is high, we can add several new AP servers to construct a load balance architecture. An additional load-balancing gateway is required to distribute network traffic automatically to each AP server.

![](img/207b1156b3e1975e9436d1783250becc_699_0.png)

Fig. 4. Mainframe architecture

Fig. 5 provides more detailed architecture of portal. The items listed in the portion of application service are the main functions for front-end and rear-end platform. The programs for these application Services are executed under CentOS which is installed in VMware.

### 3.1 Multi-tenancy Technology

Multi-tenancy technology is used in new portal system to serve and manage massive partner schools. In this portal, many tenancies (i.e., partner schools) use the same system and programs under a well-designed mechanism to maintain the resources carefully to avoid data conflict. Multi-tenancy technology can make sure the isolation of tenancies’ data. Such that each partner school owns its privacy data and can prevent data-leakage from other partner schools even they are all log in the same portal.

### 3.2 Single Sign On (SSO)

Centralized authorization control handles the access authorization for all members. Different members have different limits of authority, and thus they need to be decided to have the capability to active some application services or not. Every time member wants to active a new service, he/she needs to use password to get the authority for

![](img/207b1156b3e1975e9436d1783250becc_700_0.png)

Fig. 5. System architecture

this service again. It seems a big trouble because members must authenticate themselves several times even though on the same web portal. This is accomplished using the Lightweight Directory Access Protocol (LDAP) and stored relative information on directory developed by using OpenLDAP software.

The technique Single Sign On (SSO) can solve above trouble. Whenever a member logs in portal by his password, he also gets authority to access application systems. The process of SSO is shown in Fig. 6. As SSO provides access to many resources once the user is initially authenticated ("keys to the castle") it increases the negative impact in case the credentials are available to other persons and misused. Therefore, SSO requires an increased focus on the protection of the user credentials, and should ideally be combined with strong authentication methods like smart cards and one-time password tokens.

## 4 Content Management

Content Management System (CMS) is a tool that allows publishing, editing, modifying and deleting contents from a central interface. Also, CMS compiles that information and updates the Web site and provides procedures to manage workflow in a collaborative environment. CMS contains lots of message management programs.

![](img/207b1156b3e1975e9436d1783250becc_701_0.png)

Fig. 6. SSO flowchart

According to the configuration in the directory management (i.e., site tree builder), the message is published to update web directory. CMS integrates with other modules, including metadata tagger, HTML editor, files management and site tree builder (i.e., directory management), to provide complete functions. The relationship among these modules is shown in Fig. 7 and introduced in following.

![](img/207b1156b3e1975e9436d1783250becc_701_1.png)

Fig. 7. Data flow chart

### 4.1 File Management Module

There are many kinds of data in a web site. For example, they may be text, multimedia files (for example, word, ppt, html, flash, wmv, rm, avi, asf), XML files of message management, or user data from the web page editor. For easy management, eve-
