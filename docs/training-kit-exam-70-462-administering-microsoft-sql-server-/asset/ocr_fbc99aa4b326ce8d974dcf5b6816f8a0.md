**MORE INFO** MIRRORING WITH CERTIFICATES
You can learn more about configuring mirroring with certificates at http://msdn.microsoft.com/en-us/library/ms191140(SQL.110).aspx.

# # Changing Operating Modes

You can change database mirroring operating mode on the Mirroring page of the database’s properties. You can change to the high safety with automatic failover mode only if a witness server is present. Automatic failover occurs when the mirror instance and the witness server are able to contact each other but are unable to contact the primary instance.

You can configure the operating mode in Transact-SQL by using the ALTER DATABASE with the SAFETY option:

+   - Setting the SAFETY option to FULL will configure the database for high-safety mode. When you configure database mirroring, the session automatically starts in high-safety mode.

+   - Setting the SAFETY option to OFF will configure the database for high-performance mode.

You can add a witness to an existing session by creating the necessary endpoint on the witness, creating logins for the principal and mirror instance service accounts, and granting CONNECT privileges on the endpoint to that login. You must also create a login on the principal and mirror instances for the domain account used for the SQL Server service on the witness. If you are using certificate-based authentication, you must configure the appropriate certificates rather than the logins associated with domain accounts, as described earlier in the section on certificate-based authentication.

After you have taken these steps, you can specify the witness on the Mirroring page of the mirrored database’s properties on the principal instance. You can also use the ALTER DATABASE Transact-SQL statement with the SET WITNESS option. For example, to configure server SQL-CORE as the witness server for the AdventureMirror database when an endpoint has been configured that uses TCP port 7024, execute the statement:

```
ALTER DATABASE AdventureMirror
SET WITNESS = 'TCP://SQL-CORE:7024'
```

**MORE INFO** DATABASE MIRRORING OPERATING MODES
You can learn more about database mirroring operating modes at http://msdn.microsoft.com/en-us/library/ms190430(SQL.110).aspx.