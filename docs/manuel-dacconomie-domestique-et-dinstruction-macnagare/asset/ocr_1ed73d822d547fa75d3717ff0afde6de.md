![](bbox=[0.21, 0.05, 0.7, 0.38])

# FIGURE 11-15 The Target Servers page

+   4. On the Master Server Login Credentials page, ensure that Create A New Login If Necessary And Assign It Rights To The MSX is selected.

> > **NOTE SQL SERVER AGENT SERVICE ACCOUNTS**
> >
> > If you enlist a target server to a master server when the SQL Server Agent service account is not a member of the local Administrators group on the target, you receive an error informing you that "The enlistment operation has failed." You can resolve this error by restarting SQL Server and the SQL Server Agent service. Microsoft does not recommend adding the SQL Server Agent service account to the local Administrators group on the host service.

You can use the sp_msx_enlist stored procedure on a target server to enlist the target server in a master server. If you must switch master servers for a specific target server, you must defect from the original master server before you can enlist in a new master server. If you must change the name of a target server, you must defect prior to performing the name change. You can reenlist the target server after you have changed the name. If you must remove an existing multi-server configuration, you must first defect all target servers. To defect a server, you can right-click SQL Server Agent, choose Multi Server Administration, and then click Defect, or you can use the sp_msx_defect stored procedure on the target server.

> > **MORE INFO CONFIGURING MULTI-SERVER ENVIRONMENTS**
> >
> > You can learn more about configuring multi-server environments at http://msdn.microsoft.com/en-us/library/ms191305(SQL.110).aspx.