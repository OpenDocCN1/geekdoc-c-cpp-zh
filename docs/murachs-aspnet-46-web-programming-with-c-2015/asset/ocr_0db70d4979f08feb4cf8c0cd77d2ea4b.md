# The database options in the Settings tab of the Publish Web dialog box

![](bbox=[0.15, 0.1, 0.72, 0.47])

# Description

+   - If the Web.config file defines one or more connection strings, the names of these strings will be displayed in the Databases portion of the Settings tab. Then, if the application will use a different connection string when it’s deployed, you can enter that string or click the button with the ellipsis on it to display a dialog box that you can use to create the string.
+   - If you enter or create a new connection string, be sure the Use This Connection String at Runtime option is selected so the connection string in the Web.config file is updated.
+   - If you won’t be using a database that’s stored in the App_Data folder, you can select the Exclude Files From the App_Data Folder option.
+   - To create a database schema from a database that’s used by the application, select the Update Database option. To add data to the database, create a custom SQL script, click the Configure Database Updates link, and add the script to the dialog box that’s displayed.

# Note

+   - When you use the Web Deploy method, the Delete All Existing Files Prior to Publish option changes to Remove Additional Files at Destination. This option causes files that were previously deployed and that are no longer included in the project to be removed from the server.