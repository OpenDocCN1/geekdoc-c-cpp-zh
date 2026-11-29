![](bbox=[0.225, 0.088, 0.515, 0.305])

You can highlight one of the existing data sources, or leave the Data Source field blank, then click OK. If the Data Source field is blank, you'll be required to create a new Data Source Name (DSN) using the standard ODBC connection techniques (we'll discuss these techniques later as part of the programming sections of the book). You'll see a display similar to the one shown next once ODBC Test successfully creates a connection:

![](bbox=[0.225, 0.415, 0.575, 0.6])

Once you have a connection in place, you can begin working with the database driver. This includes using all of the predefined commands in the various ODBC Test menus, as well as entering SQL statements in the upper half of the result window.

> **Tip** The Platform SDK provides both ANSI and Unicode forms for the ODBC Test utility. Make sure you use the right utility for the type of work that you're doing. ANSI and Unicode support usually appear in separate drivers, which means that any testing you perform for one driver won't necessarily reflect capabilities in the other.

In most cases, you'll combine a set of SQL statements and menu commands. For example, I opened the Northwind database for this example, then executed a simple SQL statement that selected all of the columns from the Employees table. (Just typing the SQL statement isn't enough; you'll need to click the Execute button, which appears as a button with an exclamation mark on the toolbar.) After this, I used the Results | Describe Col All command to display a list of the columns from the Employees table. Figure 7-4 shows the result.