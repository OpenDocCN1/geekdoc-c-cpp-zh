+   - sys.database_audit_specifications_details Enables you to see information about actions that are audited at the database level
+   - fn_get_audit_file Enables you to query a file-based target for audit information

# # Configuring Login Auditing

You can configure login auditing on the Security page of the Server Properties dialog box, as shown in Figure 6-12. You can configure the following options:

+   - None: Login auditing is disabled.
+   - Failed logins only: Only failed logins are written to the error log.
+   - Successful logins only: Only successful logins are written to the error log.
+   - Both failed and successful logins: Both failed and successful logins are written to the error log.

![](bbox=[0.17, 0.34, 0.64, 0.69])

FIGURE 6-12 Login auditing

> **MORE INFO LOGIN AUDITING**
> You can learn more about login auditing at http://msdn.microsoft.com/en-us/library/ms175850.aspx.