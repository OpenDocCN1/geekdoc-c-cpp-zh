must use care when applying updates and service packs. You will need to choose whether to update all instances or only specific instances. You can control which instances you update by using the database’s graphical installer. Figure 2-13 shows the application of Service Pack 1 to a SQL Server 2008 R2 deployment when two Database Engine instances are present. SQL Server 2012 will most likely use the same interface.

![](bbox=[0.14, 0.16, 0.68, 0.49])

# FIGURE 2-13 SQL Server 2008 R2 Service Pack 1

You can also manage which instances you update by launching the update from the command line. To update a single instance of SQL Server 2012 and all shared components, use either the InstanceName parameter or the InstanceID parameter. For example, to update instance ALTERNATE, use:

```
<package_name>.exe /qs /IAcceptSQLServerLicenseTerms /Action=Patch /InstanceName=ALTERNATE
```

To update all instances of SQL Server 2012 on a host computer and all shared components, use the following command:

```
<package_name>.exe /qs /IAcceptSQLServerLicenseTerms /Action=Patch /AllInstances
```

To update SQL Server shared components only, without updating specific database instances, use the following command:

```
<package_name>.exe /qs /IAcceptSQLServerLicenseTerms /Action=Patch
```

You can also use the command line to remove updates from a specific instance and all shared components. For example, to remove an update from instance ALTERNATE, use:

```
<package_name>.exe /qs /IAcceptSQLServerLicenseTerms /Action=RemovePatch /InstanceName=ALTERNATE
```