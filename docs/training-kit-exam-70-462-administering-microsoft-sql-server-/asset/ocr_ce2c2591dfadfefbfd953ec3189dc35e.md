SQL Database Engine uses the ports listed in Table 1-4.

| Item | Port |
| :--- | :--- |
| Default Instance | TCP port 1433. |
| Named instances in default configuration | Dynamic port. You can configure named instances to use fixed TCP ports. |
| Dedicated Admin Connection | TCP port 1434. |
| SQL Server Browser service | UDP port 1434. |
| SQP Server instance running over an HTTP endpoint | TCP port 80 for CLEAR_PORT traffic. TCP port 443 for SSL_PORT traffic. |
| Service Broker | TCP port 4022. |
| Database Mirroring | Chosen by the administrator. To determine the port, execute the following query: SELECT name, protocol_desc, port, state_desc FROM sys.tcp_endpoints WHERE type_desc = 'DATABASE_MIRRORING'. |
| Replication | TCP port 1433 for default instance. |
| Tranact-SQL Debugger | TCP port 135. |

> **EXAM TIP**
> Remember what TCP ports 1433 and 1434 are for.

The ports that Reporting Services, Analysis Services, Integration Services, and other SQL features are used are listed in Table 1-5.

| Item | Port |
| :--- | :--- |
| Analysis Services | TCP port 2383 for default instance |
| SQL Server Browser Service | TCP port 2382: used only for an Analysis Services named instance |
| Reporting Services Web Services | TCP port 80 |
| Reporting Services configured for use through HTTPS | TCP port 443 |
| Integration Services: Microsoft remote procedure calls | TCP port 135 |
| Integration services run time | TCP port 135 |
| Microsoft Distributed Transaction Coordinator (MS DTC) | TCP port 135 |
| SQL Server Management Studio browse connection to browser service | UDP port 1434 |