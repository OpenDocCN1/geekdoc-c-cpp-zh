# # Intra-Edition Upgrades

It is also possible to perform an intra-edition upgrade. This might be necessary if you find that you deployed an edition that does not have all the features you need. You can perform an intra-edition upgrade only from certain editions, within the same processor architecture, and it is not possible to perform a downgrade to a “lower” edition.

You can perform the following SQL Server 2012 intra-edition upgrades:

+   - SQL Server 2012 Enterprise can be upgraded to the Business Intelligence edition.
+   - SQL Server 2012 Business Intelligence edition can be upgraded to the Enterprise edition.
+   - SQL Server 2012 Standard edition can be upgraded to the Enterprise or Business Intelligence editions.
+   - SQL Server 2012 Developer edition can be upgraded to the Enterprise, Business Intelligence, Standard, or Web editions.
+   - SQL Server 2012 Web edition can be upgraded to the Enterprise, Business Intelligence, and Standard editions.
+   - SQL Server 2012 Express edition can be upgraded to the Enterprise, Business Intelligence, Standard, and Web editions.
+   - SQL Server 2012 Evaluation edition can be upgraded to the Enterprise, Business Intelligence, Standard, and Web editions.

When performing an upgrade, remember that the version numbers of the Database Engine, Analysis Services, and Reporting Services features of an instance must be the same. For example, if a SQL Server 2008 R2 instance hosts the Database Engine and Analysis Services feature, you cannot upgrade only the Database Engine to SQL Server 2012. You must also upgrade the Analysis Services feature of the instance as well. It is possible to install a SQL Server 2012 instance on the same host server as SQL Server 2005, SQL Server 2008, or SQL Server 2008 R2.

> **MORE INFO SUPPORTED EDITION AND VERSION UPGRADES**
> 
> You can learn more about the versions and editions of SQL Server you can upgrade to SQL Server 2012 at http://msdn.microsoft.com/en-us/library/ms143391(SQL.110).aspx.

# ## Upgrade Advisor

Upgrade Advisor is a tool included with the SQL Server 2012 installation media that enables you to identify issues that will potentially block an upgrade. You can run Upgrade Advisor against SQL Server 2005, SQL Server 2008, and SQL Server 2008 R2 instances. Upgrade Advisor enables you to check the following SQL Server features:

+   - Database Engine
+   - Analysis Services