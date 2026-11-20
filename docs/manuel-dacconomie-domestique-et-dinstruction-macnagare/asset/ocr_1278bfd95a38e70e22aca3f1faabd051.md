![](bbox=[0.136, 0.053, 0.606, 0.403])

FIGURE 7-3 TCP Port 7024 used for endpoint

# Configuring Mirroring with Windows Authentication

You can configure mirroring with Windows-based authentication if the SQL Server service accounts on the principal, mirror, and witness are members of the same Active Directory domain or trusted domains. You can configure mirroring with Windows-based authentication by using SQL Server Management Studio or Transact-SQL.

If you are using a separate domain account for the SQL Server Service on each instance, you must create a login in the master database for the accounts associated with the other instances. For example, if you are using the SQL-A-SVC domain account for the SQL Server Service on server SQL-A and you want to configure SQL-B as a mirrored instance, you must create a login for SQL-A-SVC on instance SQL-B. You must also create a login on instance SQL-A for whatever domain account is associated with the SQL Server Service for SQL-B.

To configure mirroring using high-safety mode with a witness server, using Windows authentication, perform the following steps:

+   1. Ensure that you have performed the prerequisite steps, including restoring a backup of the database and transaction log on the mirror instance by using the WITH NORECOVERY option.

+   2. Ensure that necessary logins have been created if different domain accounts are used for the SQL Server service on each instance that will participate in the mirroring. You must also perform this step on the witness server.