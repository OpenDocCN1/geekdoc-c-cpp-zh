# The menu for changing the starting page, renaming files, and deleting files

![](bbox=[0.15, 0.11, 0.82, 0.51])

# How to change the starting page for a web site

+   Right-click on the aspx file and select Set As Start Page from the shortcut menu.

# How to rename a web form

+   Create a web form with the new name. Next, copy and paste the aspx and C# code from the old web form into the new one, but don't include the page directive for the old aspx file. Then, delete the old form.

# How to rename a single file

+   Right-click on the file, select Rename from the shortcut menu, and change the name.

# How to delete a file from the web site

+   Right-click on the file and select Delete from the shortcut menu. If the file is an aspx file, that will delete both the aspx file and its code-behind file from the web site.

+   Another alternative is to select Exclude from Project from the shortcut menu for the file.

# Description

+   By default, the starting page for an ASP.NET web site is Default.aspx. If that isn't the page that you want the site started with, you need to change the starting page.

+   Warning: If you use the Rename command to rename a web form, the file names are changed, but the name of the Inherits class in the page directive isn't changed.