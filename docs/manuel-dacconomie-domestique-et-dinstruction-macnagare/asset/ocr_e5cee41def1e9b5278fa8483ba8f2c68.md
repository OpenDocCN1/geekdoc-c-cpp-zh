![](bbox=[0.14, 0.05, 0.69, 0.36])

# FIGURE 10-13 The Reports menu

# Using Custom Reports

Custom reports can be downloaded, installed, and easily accessed from the Custom Reports menu. The SQL Server 2012 Performance Dashboard Reports page provides a quick and simple method to see current and historical reports for a database. It includes many links to other reports for additional information.

> MORE INFO | SQL SERVER 2012 PERFORMANCE DASHBOARD REPORT
> You can download the Performance Dashboard Custom Reports installer from the Microsoft Download Center at http://www.microsoft.com/download/en/details.aspx?id=29063.

After you install the custom reports, you access them in Object Explorer by right-clicking the instance, selecting Reports, and then selecting Custom Reports. The first time you do this, you are prompted for a location of the report definition language file (.rdl). The default location for the Performance Dashboard files is C:\Program Files (x86)\Microsoft SQL Server\110\Tools\Performance Dashboard. To create this file location, select the performance_dashboard_main.rdl file. Then, on subsequent selection of Reports, a new menu item named performance_dashboard_main appears. Select it to display the report.

Be sure to run the installer with elevated permissions. If you do not, and running the custom report tells you that the stored procedures are not installed, execute the setup.sql file, found in the Install directory, with elevated privileges.