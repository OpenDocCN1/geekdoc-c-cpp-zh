However, the recommended method for starting MySQL is through the mysqld_safe startup script in the bin directory of your MySQL installation:

```
# bin/mysqld_safe --user=mysql &
```

# Securing Your MySQL Connection

You can connect to the MySQL monitor (command-line interface) or other MySQL applications in several different ways, each of which has its own security risks. If your MySQL installation is on your own workstation, you have less to worry about than users who have to use a network connection to reach their server.

If MySQL is installed on your workstation, your biggest security concern is leaving your workstation unattended with your MySQL monitor or MySQL GUI administration tool up and running. In this type of situation, anyone can walk over and delete data, insert bogus data, or shut down the server. Use a screensaver or lock-screen mechanism with a password if you must leave your workstation unattended in a public area.

If MySQL is installed on a server outside your network, the security of the connection should be of some concern. As with any transmission of data over the Internet, data can be intercepted. If the transmission is unencrypted, the person who intercepted the data can piece it together and use the information. Suppose that the unencrypted transmission is your MySQL login information; a rogue individual now has access to your database, masquerading as you.

One way to prevent this from happening is to connect to MySQL through a secure connection such as Secure Shell (SSH), through which all transmissions to and from the remote machine are encrypted. Similarly, if you use a web-based administration interface, such as the highly recommended phpMyAdmin (see http://www.phpmyadmin.net/) for more information, and note that phpMyAdmin is installed as part of the XAMPP-based QuickStart installation in Appendix A, “Installation QuickStart Guide with XAMPP”) or another tool used by your Internet service provider, access that tool over a secure connection.

In the next section, you learn about the MySQL privilege system, which helps secure your database even further.

# Introducing the MySQL Privilege System

MySQL maintains its own set of user accounts and privilege system separate from the operating system. Moreover, the MySQL privilege system is always on. The first time you try to connect, and for each subsequent action you perform, MySQL checks the following three things:

+   - Where you are accessing the database from (your host)
+   - Who you say you are (your username and password)
+   - What you’re allowed to do (your command privileges)