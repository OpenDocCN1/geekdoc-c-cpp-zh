# # Lesson 1: Managing Database Permissions

Database permissions enable you to control which actions can and cannot be performed by security principals at the database level. Configuring database permissions involves understanding which permissions are available at the database level and how those permissions can be granted, denied, and revoked.

+   After this lesson, you will be able to:
+   - Configure database security.
+   - Manage database-level permissions.
+   - Protect database objects from modification.
+   Estimated lesson time: 60 minutes

# ## Understanding Securables

A securable is an item in SQL Server for which you can assign permissions. Securables can be contained within other securables; the term for these nested hierarchies is scope. SQL Server 2012 has the following securables at the database scope:

+   - User
+   - Database role
+   - Application role
+   - Assembly
+   - Message type
+   - Route
+   - Service
+   - Remote service binding
+   - Full-text catalog
+   - Certificate
+   - Asymmetric key
+   - Symmetric key
+   - Contract
+   - Schema

The schema scope contains the following securables:

+   - Type
+   - XML schema collection
+   - Object