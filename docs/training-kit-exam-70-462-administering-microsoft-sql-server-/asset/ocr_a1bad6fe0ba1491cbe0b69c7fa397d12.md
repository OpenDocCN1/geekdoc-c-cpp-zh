# Hard Disk Requirements

The amount of storage space required for the SQL Server 2012 program files depends on the features you install. If fully installed, features consume the amount of disk space listed in Table 1-2.

# TABLE 1-2 Feature Hard Disk Requirements

| Feature | Disk space used |
|---|---|
| Analysis Services and data files | 345 MB |
| Client Components | 1823 MB |
| Database Engine and data files, Replication, Full-Text Search, and Data Quality Services | 811 MB |
| Integration Services | 591 MB |
| Master Data Services | 243 MB |
| Reporting Services and Report Manager | 304 MB |

Windows Installer uses temporary files on the system drive during installation. The installation process consumes at least 4 GB of space on the system drive during setup, even when SQL Server features are installed on a different volume. SQL Server Books Online (BOL) is not included with the SQL Server 2012 setup media and can be downloaded from the Microsoft website. When downloaded, BOL consumes approximately 200 MB of disk space.

You can configure the location where features are stored during setup. Figure 1-1 shows the dialog box in which you can configure the location of directories and files used by Database Engine.

![](bbox=[0.13, 0.55, 0.68, 0.88])

# FIGURE 1-1 Database Engine directory configuration