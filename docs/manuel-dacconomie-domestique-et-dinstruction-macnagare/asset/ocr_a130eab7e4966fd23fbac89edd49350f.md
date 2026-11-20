# Lesson 1: Migrating to SQL Server 2012

This lesson covers migrating to SQL Server 2012 from previous versions of SQL Server, including other SQL Server 2012 instances. Migration includes not only moving or copying databases but also moving security principals such as SQL logins. You also learn about the circumstances under which you can upgrade an instance of SQL Server 2005, SQL Server 2008, or SQL Server 2008 R2 to SQL Server 2012.

# After this lesson, you will be able to:

+   - Upgrade an instance to SQL Server 2012.
+   - Copy a database from one instance to another.
+   - Migrate SQL logins to SQL Server 2012.
+   - Migrate to SQL Server 2012 from a previous version.
+   - Migrate data to SQL Server 2012 from other sources.

Estimated lesson time: 60 minutes

# Upgrading an Instance to SQL Server 2012

Upgrading an instance is the process by which you upgrade the SQL Server program files from a previous version of SQL Server to SQL Server 2012. The upgrade process can minimize the complexity of transitioning to SQL Server 2012 because all databases and security settings are moved to the new platform when you perform an upgrade. Whether you are able to perform an upgrade depends on the answers to the following questions.

+   - From which edition of SQL Server are you upgrading? This will limit the editions of SQL Server 2012 to which you can upgrade.
+   - From which SQL instance processor architecture are you upgrading? You can upgrade only to a SQL Server 2012 instance that uses the same processor architecture.
+   - The host operating system, including processor architecture (x86 or x64), will influence whether the desired upgrade is possible.

Previous versions of SQL Server support the Itanium architecture, a special 64-bit processor architecture that is different from the x64 architecture supported by SQL Server 2012. The Itanium architecture is not supported by SQL Server 2012, and you cannot upgrade any Itanium edition of a previous version of SQL Server to SQL Server 2012. If you have a database hosted on an Itanium-architecture SQL Server 2012 instance, you must perform a migration rather than an upgrade to SQL Server 2012.