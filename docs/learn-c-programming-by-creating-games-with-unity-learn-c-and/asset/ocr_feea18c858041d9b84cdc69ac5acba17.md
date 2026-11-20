through PHP, along with a PHP example.

# MySQL

MySQL can be administered with phpMyAdmin.

To connect to the MySQL server from your own scripts use the following connection parameters:

| Host | localhost |
| Port | 3306 |
| User | root |
| Password | root |
| Socket | /Applications/MAMP/tmp/mysql/mysql.sock |

Figure 10-14: Default settings for the database

![](bbox=[0.12, 0.38, 0.56, 0.59])

Figure 10-15: Example PHP script

So, at this stage, our servers are running; the only thing that we need to do is to create a database; note that because this set-up will be used locally, we can use the default user root which has, by default, all access privileges to the database (e.g., READ, WRITE, UPDATE, and SELECT, etc.). So let's create a new database:

Select the tool PHPMyAdmin from the drop-down menu located at the top of the browser in the page that is already open (as described on the next figure).