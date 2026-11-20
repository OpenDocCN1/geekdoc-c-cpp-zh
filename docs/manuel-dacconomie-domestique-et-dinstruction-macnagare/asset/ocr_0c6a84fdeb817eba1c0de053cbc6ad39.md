The primary difference between running SQL Server 2012 on a traditional deployment and running it within a virtual machine is that Microsoft recommends shutting down SQL 2012 instances that are running inside virtual machines before shutting down the virtual machines.

MORE INFO VIRTUALIZATION BEST PRACTICES
You can learn more about SQL Server virtualization best practices at http://sqlcat.com/sqlcat/b/whitepapers/archive/2008/10/03/running-sql-server-2008-in-a-hyper-v-environment-best-practices-and-performance-recommendations.aspx.

# Designing the Installation

Prior to installing SQL Server 2012, you need to know which components, known as features, to install to accomplish your objectives. Two types of features are available when installing SQL Server 2012: instance features and shared features. Instance features can operate side by side and are separate for each instance of SQL Server 2012. The following instance features are available in SQL Server 2012 Enterprise edition:

+   - **Database Engine Services** Provides the core service for storing, processing, and securing data; provides controlled access, rapid transaction processing, and high availability
+   - **SQL Server Replication** Allows for copying and distributing data and database objects from one database to another; supports synchronization of databases for consistency
+   - **Full-Text and Semantic Extractions For Search** Supports Full-Text Extraction for fast text search; supports Semantic Extraction for key phrases and similarity search
+   - **Data Quality Services** Facilitates both computer-assisted and interactive methods of managing data source quality and integrity
+   - **Analysis Services** Supports online analytical processing (OLAP) and data mining
+   - **Reporting Services – Native** Facilitates the creation, management, and delivery of reports through email and interactive web-based formats

Shared features need to be installed only once and can be used, where appropriate, by all instances on a single server. Shared features are as follows:

+   - **Reporting Services – SharePoint** Integrates report viewing and management through SharePoint.
+   - **Reporting Services Add-in for SharePoint Products** Provides management and user interfaces that allow integration between SharePoint and SQL Server Reporting Services (SSRS).
+   - **Data Quality Client** Interacts with data source quality and integrity services.