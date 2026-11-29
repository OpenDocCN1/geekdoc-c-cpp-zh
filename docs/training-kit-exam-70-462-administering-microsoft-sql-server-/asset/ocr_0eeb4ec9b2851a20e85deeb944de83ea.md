3. Which of the following statements or stored procedures do you use to add database users to a fixed database role?

+   A. ALTER SERVER ROLE
+   B. ALTER ROLE
+   C. sp_addrolemember
+   D. CREATE ROLE

4. To which of the following fixed database roles should you add a database user if you want to grant the ability to manage database access for logins without assigning unnecessary privileges?

+   A. db_owner
+   B. db_accessadmin
+   C. db_securityadmin
+   D. db_ddladmin

5. Which of the following steps must you take before you can create a database that allows database logins that do not map to a SQL Server login?

+   A. Enable contained database authentication at the instance level.
+   B. Disable contained database authentication at the instance level. Create a user-defined server role.
+   C. Create a flexible database role.
+   D. Create a user-defined server role.

# Case Scenarios

In the following case scenarios, you apply what you have learned about managing logins, users, roles, and contained databases. You can find answers to these questions in the “Answers” section at the end of this chapter.

# Case Scenario 1: Instance-Level Permissions for Contoso's Accountants

You are the database administrator at Contoso, and you are deploying an instance of SQL Server 2012 that members of the accounting and finance departments will use. All members of the accounting and finance departments have accounts in the Contoso Active Directory domain. There are no accounting or finance-based domain security groups. In the accounting department are 20 users who require access to the SQL Server 2012 instance. These users require specific permissions that differ from those available in the fixed server-level roles. In