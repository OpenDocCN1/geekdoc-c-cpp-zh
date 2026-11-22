Finally, after we're done with the database operations, we close the connection using the `mysql_close` function:

# C:

```
mysql_close(con);
```

This is a basic overview of how to connect to a MySQL database using C and the MySQL Connector/C library. There's a lot more you can do, including prepared statements, error handling, and more. However, this should give you a good starting point for working with MySQL databases in your C programs. Always remember to check the return values of the functions and handle any errors that might occur.