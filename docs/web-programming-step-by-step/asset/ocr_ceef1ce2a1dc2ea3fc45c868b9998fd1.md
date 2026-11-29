# 13.2.1 Connecting to MySQL

Eventually we will write code in a server-side programming language to connect to a database and query it. But that code will contain SQL statements in it, and before we begin to write such code we should practice bare SQL syntax in the simplest environment possible. The easiest way to practice SQL queries is to log in to a web server using an SSH terminal program, type the commands directly into the MySQL command-line interpreter, and examine the results.

First you will need to connect to a MySQL database server that has a database to query. There may already be a database server set up for you to which you have credentials (a user name and password). If not, you can install MySQL on your own computer from the MySQL web site listed in the References section of this chapter.

First, log onto the server that is hosting the MySQL database. Once logged into the server, you should be able to connect to MySQL..

+   - Run your computer's SSH or terminal program and connect to your database server.
+   - Run the mysql program to start the MySQL client. Type your password when prompted.
+   - At the mysql> prompt, type a SQL query and press Enter to view its results.

Example 13.1 shows the syntax for the mysql command-line interpreter program. The -u option specifies the MySQL user name to use. The -p option specifies that your user requires a password. After logging in successfully, you should see some introductory information followed by a mysql> prompt where you can now type queries. Figure 13.3 shows the appearance on one Windows system.

```
mysql -u username -p
```

# Example 13.1 Syntax template for MySQL command line

![](bbox=[0.05, 0.49, 0.95, 0.79])

# Figure 13.3 Connecting to database server with SSH

You can quit the MySQL client at any time by typing QUIT or \q at the MySQL prompt.