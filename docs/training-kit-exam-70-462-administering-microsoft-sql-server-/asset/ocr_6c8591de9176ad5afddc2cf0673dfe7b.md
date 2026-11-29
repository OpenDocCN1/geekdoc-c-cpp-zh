+   3. In SQL Server Management Studio, connect to the primary instance, right-click the database that you want to mirror, choose Tasks, and then choose Mirror.
+   
+   4. On the Mirroring page of Database Properties, click Configure Security to open the Configure Database Mirroring Security Wizard. Click Next.
+   
+   5. On the Include Witness Server page, choose Yes and click Next.
+   
+   6. On the Choose Servers To Configure page, choose whether to save security configuration information on the Witness server instance. Security configuration information is saved by default on the Principal and Mirror server instances.
+   
+   7. On the Principal Server Instance page, shown in Figure 7-4, either accept the default listener port or configure an alternate port. You can also accept the default endpoint name or configure an alternate endpoint name.

![](bbox=[0.212, 0.302, 0.662, 0.622])

FIGURE 7-4 Principal server instance

+   8. On the Mirror Server Instance page, click Connect to open the Connect To Server dialog box. You must make this connection to the mirror instance by using a login or account that has the CREATE ENDPOINT permission or membership in the sysadmin fixed server role on the mirror instance. Note and, if necessary, alter the assigned listener port and endpoint name and then click Next.
+   
+   9. On the Witness Server Instance page, shown in Figure 7-5, choose a third instance to function as the witness server. Click Connect to open the Connect To Server dialog box. As with connecting to the mirror server, you must connect with an account that has the CREATE ENDPOINT permission or is a member of the sysadmin fixed server role on the witness instance.