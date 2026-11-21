# The Prerequisites dialog box

![](bbox=[0.153, 0.102, 0.656, 0.428])

# How to add the SQL Server 2014 Express LocalDB prerequisites

+   1. Go to https://github.com/kjbartel/SqlLocalDB2014-Bootstrapper and click the Download Zip button above the list of folders and files that are included in the download.

+   2. When the download is complete, locate the SqlLocalDB2014-Bootstrapper-master.zip file and extract its folders and files. This will create a folder named SqlLocalDB2014-Bootstrapper-master in the same folder as the zip file.

+   3. Expand this folder, and then copy the SqlLocalDB2014 and SqlLocalDB2014SP1 folders to this folder: C:\Program Files (x86)\Microsoft Visual Studio 14.0\SDK\Bootstrapper\Packages.

# Description

+   • The target framework for the application is included as a prerequisite by default, which is usually what you want. Then, the installation program will download and install the Framework from Microsoft’s website.

+   • If additional components are required by an application, you can include them by selecting the appropriate options from the Prerequisites dialog box.

+   • By default, SQL Server 2014 Express LocalDB and SQL Server 2014 Express LocalDB SP1 aren’t included in the list of prerequisites. To add them, you can download and install the bootstrap package that contains them as described above. Currently, no bootstrap package exists for SQL Server 2014 Express.