Configuration tool (dcomcnfg.exe) to grant specific users access to SQL Server Integration Services (SSIS). To do this, perform the following steps:

+   1. Run Dcomcnfg.exe from the Search Programs and Files text box.
+   2. Expand the Component Services, Computers, My Computer, and DCOM Config nodes.
+   3. Right-click Microsoft SQL Server Integration Services 11.0 and choose Properties.
+   4. On the Security tab, shown in Figure 3-7, click Edit in Launch And Activation Permissions.

![](bbox=[0.19, 0.22, 0.46, 0.51])

FIGURE 3-7 Use Dcomcnfg.exe for Integration Services permissions

+   5. Add users and assign permissions. You can assign the following permissions:

+   - Local Launch
+   - Remote Launch
+   - Local Activation
+   - Remote Activation

**MORE INFO INTEGRATION SERVICES**
You can learn more about Integration Services at http://msdn.microsoft.com/en-us/library/ms143731(SQL.110).aspx.