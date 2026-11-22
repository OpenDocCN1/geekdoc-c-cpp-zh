
your environment by setting the USER variable. For example, you can use the following set command to specify a username of sampadm:

```
C:\> set USER=sampadm
```

If you set the USER environment variable by using the System item in the Control Panel, it takes effect for each console window and you won't have to issue it at the prompt.

- -p (alternative form: --password)

This option tells mysql to ask you for your MySQL password by displaying an Enter password: prompt. For example:

```
% mysql -h host_name -p user_name
```

```
Enter password:
```

When you see the Enter password prompt, type in your password. (The password won't be echoed to the screen, in case someone's looking over your shoulder.) Note that your MySQL password is not necessarily the same as the password that you use to log in to Unix or Windows.

If you omit the -p option, mysql assumes that you don't need one and doesn't prompt for it.

Another way to specify this option is to indicate the password value directly on the command line by typing the option as -pyour_pass (alternative form: --password=your_pass). However, for security reasons, it's best not to do that. The password becomes visible to others that way.

If you do decide to specify the password on the command line, note particularly that there is no space between the -p option and the following password value. This behavior of -p is a common point of confusion, because it differs from the -h and -u options, which are associated with the word that follows them regardless of whether there is a space between the option and the word.

Suppose that your MySQL username and password are sampadm and secret. If the MySQL server is running on the same host where you are going to run mysql, you can leave out the -h option and the mysql command to connect to the server. It looks like this:

```
$ mysql -p -u sampadm
```

```
Enter password: ******
```

After you enter the command, mysql prints Enter password: to prompt for your password, and you type it in (the ****** indicates where you type secret).

If all goes well, mysql prints a greeting and a mysql> prompt indicating that it is waiting for you to issue queries. The full startup sequence looks something like this:

```
% mysql -p -u sampadm
Enter password: ******
Welcome to the MySQL monitor. Commands end with ; or \g.
Your MySQL connection id is 13762
Server version: 5.0.60-log
```

Type 'help;' or '\h' for help. Type '\c' to clear the buffer.

```
mysql>
```

To connect to a server running on some other machine, it's necessary to specify the host-name using an -h option. If that host is cobra.snake.net, the command looks like this:

```
% mysql -h cobra.snake.net -p -u sampadm
```

In most of the examples that follow that show a mysql command line, I'm going to leave out the -h, -u, and -p options for brevity and assume that you'll supply whatever options are necessary. You'll also need to use the same options when you run other MySQL programs, such as mysqlshow.

After you've established a connection to the server, you can terminate your session any time by typing quit:

```
mysql> quit
Bye
```

You can also quit by typing exit or \q. On Unix, Control-D also quits.

When you're just starting to learn MySQL, you'll probably consider its security system to be an annoyance because it makes it harder to do what you want. (You must have permission to create and access a database, and you must specify your name and password whenever you connect to the server.) However, after you've moved beyond the sample database used in this book to entering and using your own records, your perspective will change radically. Then you'll appreciate the way that MySQL keeps other people from snooping through (or worse, destroying) your information.

There are ways to set up your working environment so that you don't have to specify connection parameters on the command line each time you run mysql. These are discussed in Section 1.5, “Tips for Interacting with mysql.” The most common method for simplifying the connection process is to store your connection parameters in an option file. You might want to check that section right now to see how to set up such a file.

## 1.4.4 Executing SQL Statements

After you've connected to the server, you're ready to issue SQL statement for the server to execute. This section describes some general principles about interacting with mysql that you should know.

To enter a statement in mysql, just type it in. At the end of the statement, type a semicolon character (;) and press Enter. The semicolon tells mysql that the statement is complete. After you enter a statement, mysql sends it to the server to be executed. The server processes it and sends the result back to mysql, which displays the result to you.

The following example shows a simple statement that asks for the current date and time:

```
mysql> SELECT NOW();
+---------------------+
| NOW()             |
+---------------------+
| 2008-03-21 10:51:23 |
+---------------------+
1 row in set (0.00 sec)
```

Another way to terminate a statement is to use \g ("go") rather than a semicolon:

```
mysql> SELECT NOW()\g
+---------------------+
| NOW()             |
+---------------------+
| 2008-03-21 10:51:28 |
+---------------------+
1 row in set (0.00 sec)
```

Or you can use \G, which displays the results in "vertical" format, one value per line:

```
mysql> SELECT NOW(), USER(), VERSION()\G
*************************** 1. row ***************************
       NOW(): 2008-03-21 10:51:34
      USER(): sampadm@localhost
  VERSION(): 5.0.60-log
1 row in set (0.03 sec)
```

For a statement that generates short output lines, \G is not so useful, but if the lines are so long that they wrap around on your screen, \G can make the output much easier to read.

mysql> displays the statement result and a line that shows the number of rows the result consists of and the time elapsed during statement processing. In subsequent examples, I usually will not show the row-count line.

Because mysql> waits for the statement terminator, you need not enter a statement all on a single line. You can spread it over several lines if you want:

```
mysql> SELECT NOW(),
-> USER(),
-> VERSION()
-> ;
```

| NOW() | USER() | VERSION() |
|---|---|---|
| 2008-03-21 10:51:37 | sampadm@localhost | 5.0.60-log |

Observe how the prompt changes from mysql> to -> after you enter the first line of the statement. That tells you that mysql> thinks you're still entering the statement, which is important feedback. If you forget the semicolon at the end of a statement, the changed prompt helps you realize that mysql> is still waiting for something. Otherwise, you'll be waiting impatiently, wondering why it's taking MySQL so long to execute your statement, and mysql will be waiting patiently for you to finish entering your statement! (mysql has several other prompts as well; they're all discussed in Appendix F, "MySQL Program Reference".)

If you've begun entering a multiple-line statement and decide that you don't want to execute it, type \c to clear (cancel) it:

```
mysql> SELECT NOW()
-> VERSION(),
-> \c
mysql>
```

Notice how the prompt changes back to mysql> to indicate that mysql is ready for a new statement.

The converse of entering a statement over several lines is to enter multiple statements on a single line, separated by terminators:

```
mysql> SELECT NOW();SELECT USER();SELECT VERSION();
+---------------------+
| NOW()               |
+---------------------+
| 2008-03-21 10:52:31 |
+---------------------+
+---------------------+
| USER()              |
+---------------------+
| sampadm@localhost   |
+---------------------+
+---------------+
| VERSION()     |
+---------------+
| 5.0.60-log    |
+---------------+
```

For the most part, it doesn't matter whether you enter statements using uppercase, lowercase, or mixed case. These statements all retrieve the same information (although the column headings displayed for the result will differ in lettercase):

```
SELECT USER();
select user();
Select USER();
```

The examples in this book use uppercase for SQL keywords and function names, and lowercase for database, table, and column names.

When you invoke a function in a statement, it is best to have no space between the function name and the following parenthesis. In some cases, a space can cause a syntax error to occur.
