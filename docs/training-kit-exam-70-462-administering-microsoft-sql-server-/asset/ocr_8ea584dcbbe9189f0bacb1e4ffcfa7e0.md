# Lesson 1: Planning Your Installation

In this lesson, you'll learn how to evaluate a given set of installation requirements, determine an appropriate deployment plan, and determine appropriate hardware on which to run SQL Server 2012. You'll learn how to plan the installation of SQL Server 2012 on the Server Core version of Windows Server 2008 R2 SP1 and find out how you can perform an initial performance benchmark.

+   After this lesson, you will be able to:
+   - Evaluate the installation requirements.
+   - Design the installation of SQL Server and its components.
+   - Plan for capacity.
+   - Determine hardware requirements.
+   - Design storage for new databases.
+   - Configure a standby database for reporting purposes.
+   - Plan Server Core–mode installation.
+   - Perform an initial performance benchmark.
+   
+   Estimated lesson time: 60 minutes

# Evaluating Installation Requirements

When evaluating installation requirements, you must determine which SQL Server 2012 features are necessary, given your organization's installation needs and the operating system and hardware configuration required to support that deployment. For example, if you must support only eight processor cores, database mirroring, and the SQL Server Import and Export Wizard, SQL Server 2012 Standard edition might be appropriate. If your organization needs more than 16 processor cores, you must deploy SQL Server 2012 Enterprise edition.

**MORE INFO COMPREHENSIVE FEATURES BY EDITION**

When each feature is discussed throughout this book, the editions that support that feature are listed. Rather than reproduce many pages of feature tables, a comprehensive list of available features of each edition of SQL Server 2012 is available in the following document: http://msdn.microsoft.com/en-us/library/cc645993(v=SQL.110).aspx.