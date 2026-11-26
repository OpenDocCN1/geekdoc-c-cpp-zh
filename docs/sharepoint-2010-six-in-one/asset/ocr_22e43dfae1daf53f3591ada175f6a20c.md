If the Enterprise tab is not available, confirm exactly what version of SharePoint is installed in your farm. In Central Administration, navigate to Upgrade and Migration and click Convert Farm License Type.

For Quota Template, change the drop-down list to Personal Site. This will tell SharePoint that the storage limit for each individual My Site will be 100 MB. If at any time these limits need to be changed, it’s possible to increase or decrease the storage limits using Central Administration or PowerShell. See “Manage Site Collection Storage Limits (SharePoint Server 2010)” at http://technet.microsoft.com/en-us/library/cc263480.aspx for more information.

Before moving on to configuring the User Profile Service, the implications of self-creating My Site personal sites should be explored. By following the previous steps, you have isolated the main content web application from the My Site web application. This is best practice for many reasons, but one of the main concerns is related to the size and growth of the actual content database. With MOSS 2007, the recommended limit for a content database was 100 GB. This recommendation has been raised to 200 GB with SharePoint 2010. Keep in mind that if this limit is reached, the farm will not crash. The performance of the SharePoint farm will start to gradually degrade when recommended limits are exceeded.

The quota template mentioned earlier is a set limit for how large one person’s My Site personal site can grow to. The default value set by SharePoint is 100 megabytes (MB). These sites are stored by SharePoint inside content databases that reside inside SQL Server. Since we know what the My Site quota template is (100MB), and we know the preferred growth limit of a content database (200GB), we can start to plan or stage the content databases ahead of time. Chances are high that the number of My Site personal sites created by employees will not fit inside one content database if your goal is to keep the size of the content database under 200GB. Table 14-2 attempts to visualize how to stage databases. The figure of 200 GB is equal to 204,800 MB, which based on the boundary that was set earlier (the default value of 100 MB) is equal to 2,048 My Site personal sites.

# TABLE 14-2: Plan for My Site Limits

| STORAGE LIMIT | MAX SIZE DATABASE | MAX MY SITES |
|---|---|---|
| 50 MB | 204,800 MB | 4,096 |
| 100 MB | 204,800 MB | 2,048 |
| 200 MB | 204,800 MB | 1,024 |
| 800 MB | 204,800 MB | 256 |

Regardless of the number of employees at an institution, the number of My Site personal sites that should be hosted in one content database decreases dramatically as the storage limit for each site increases. Table 14-3 displays how the number of databases increases as the number of employees and