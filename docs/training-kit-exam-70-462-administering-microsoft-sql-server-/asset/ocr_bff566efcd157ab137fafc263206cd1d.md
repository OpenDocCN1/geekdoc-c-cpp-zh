# Lesson 2: Troubleshooting SQL Server Security

Troubleshooting SQL Server security involves ensuring that the security settings configured for an instance or database match the security requirements for that instance or database. In this lesson, you learn how to configure security settings for authentication and learn the catalog views and Transact-SQL statements you can use to resolve problems with SQL Server security.

After this lesson, you will be able to:

+   - Troubleshoot authentication.
+   - Troubleshoot certificates and keys.
+   - Troubleshoot endpoints.

Estimated lesson time: 60 minutes

# Troubleshooting Authentication

![](bbox=[0.076, 0.413, 0.116, 0.443])

The most common authentication problem is a security principal being unable to access the Database Engine instance, or a specific database in the case of contained databases, because of a forgotten password. Forgotten passwords must be reset, which is usually triggered by a call to the service desk.

When SQL Server authentication is enabled, Group Policy controls how long an account is locked out, how many failed logins trigger a lockout, and the duration over which the logins must occur to trigger a lockout. These factors depend on the configuration of the following three Group Policy items, found in the Computer Configuration\Policies\Windows Settings\Security Settings\Account Policies\Account Lockout Policy Group Policy node:

+   - **Account Lockout Duration** The length of time an account is locked out
+   - **Account Lockout Threshold** The number of failed logins that must occur to trigger a lockout
+   - **Reset Account Lockout Counter After** The duration in which the failed logins must occur to trigger a lockout

The default configuration of Active Directory does not define an account lockout policy. If some connections can be established while others cannot be established, check the Status page of the login’s properties, as shown in Figure 6-4, to verify the following:

If some connections can be established while others cannot be established, check the Status page of the login’s properties, as shown in Figure 6-4, to verify the following:

+   - Does the login have permission to connect to the Database Engine?
+   - Is the login disabled?
+   - If the login uses SQL Server authentication, has the login been locked out?