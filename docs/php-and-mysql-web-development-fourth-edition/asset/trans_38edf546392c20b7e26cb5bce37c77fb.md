

```
case '?':
    my_print_help (my_opts);    /* print help message */
    exit (0);

case 'p':                     /* password */
    if (!argument)            /* no value given; solicit it later */
        ask_password = 1;
    else                      /* copy password, overwrite original */
    {
        opt_password = strdup (argument);
        if (opt_password == NULL)
        {
            print_error (NULL, "could not allocate password buffer");
            exit (1);
        }
    }
    while (*argument)
    {
        *argument++ = 'X';
        ask_password = 0;
    }
    break;

return (0);
```

```
int
main (int argc, char *argv[])
{
    int opt_err;

    MY_INIT (argv[0]);
    load_defaults ("my", client_groups, &argc, &argv);

    if ((opt_err = handle_options (&argc, &argv, my_opts, get_one_option)))
        exit (opt_err);

    /* solicit password if necessary */
    if (ask_password)
        opt_password = get_tty_password (NULL);

    /* get database name if present on command line */
    if (argc > 0)
    {
        opt_db_name = argv[0];
        --argc; ++argv;
    }

    /* initialize client library */
    if (mysql_library_init (0, NULL, NULL))
    {
        print_error (NULL, "mysql_library_init() failed");
        exit (1);
    }

    /* initialize connection handler */
    conn = mysql_init (NULL);
    if (conn == NULL)
    {
        print_error (NULL, "mysql_init() failed (probably out of memory)");
        exit (1);
    }

    /* connect to server */
    if (mysql_real_connect (conn, opt_host_name, opt_user_name, opt_password,
        opt_db_name, opt_port_num, opt_socket_name, opt_flags) == NULL)
    {
        print_error (conn, "mysql_real_connect() failed");
        mysql_close (conn);
        exit (1);
    }

    /* ... Issue statements and process results here ... */

    /* disconnect from server, terminate client library */
    mysql_close (conn);
    mysql_library_end ();
    exit (0);
}
```

Compared to the connect1 and show_opt programs that we developed earlier, connect2 does a few new things:

- It enables a default database to be specified as a command-line argument. This is consistent with the behavior of the standard clients in MySQL distributions.

- If a password value is present in the argument vector, get_one_option() makes a copy of it and then overwrites the original. This minimizes the time window during which a password specified on the command line is visible to ps or to other system status programs. (The window is only minimized, not eliminated. Specifying passwords on the command line still is a security risk.)

- If a password option was given without a value, get_one_option() sets a flag to indicate that the program should prompt the user for a password. That's done in main() after all options have been processed, using the get_tty_password() function. This is a utility routine in the client library that prompts for a password without echoing it on the screen. You may ask, “Why not just call getpass()?” The answer is that not all systems have that function (for example, Windows does not).

get_tty_password() is portable across systems because it's configured to adjust to system idiosyncrasies.

Compile and link connect2, and then try running it:

```
% ./connect2
```

If connect2 produces no output (as just shown), it connected successfully. On the other hand, you might see something like this:

```
% ./connect2
mysql_real_connect() failed:
Error 1045 (28000): Access denied for user 'sampadm'@'localhost'.
(using password: NO)
```

This output indicates no connection was established, and it says why. In this case, Access denied means that you need to supply appropriate connection parameters. With connect1, there was no way to do so short of editing and recompiling. connect2 connects to the MySQL server according to the options you specify on the command line or in an option file. Assume that there is no option file to complicate matters. If you invoke connect2 with no arguments, it connects to localhost and passes your Unix login name and no password to the server. If instead you invoke connect2 as shown in the following command, it prompts for a password (because there is no password value immediately following -p), connects to some_host, and passes the username some_user to the server as well as the password you type in:

```
% ./connect2 -h some_host -p -u some_user some_db
```

connect2 also passes the database name some_db to mysql_real_connect() to make that the default database. If there is an option file, its contents are processed and used to modify the connection parameters accordingly.

Let's step back for a moment and consider what's been achieved so far. The work that has gone into producing connect2 accomplishes something that's necessary for every MySQL client: connecting to the server using appropriate parameters. It also does a good job of reporting errors if the connection attempt fails. What we have now serves as a framework that can be used as the basis for many different client programs. To write a new client, do this:

- 1. Make a copy of connect2.c.

- 2. If the program accepts additional options other than the standard ones that connect2.c knows about, add them to the my_opts array and modify the option-processing loop.

- 3. Add your own application-specific code between the connect and disconnect calls.

And you're done.

All the real action for your application will take place between the mysql_real_connect() and mysql_close() calls, but having a reusable skeleton means

## 7.4 Processing SQL Statements

The purpose of connecting to the server is to conduct a conversation with it while the connection is open. This section shows how to communicate with the server to process statements. Each statement you execute involves the following steps:

- 1. Construct the statement. The way you do this depends on the contents of the statement—in particular, whether it contains binary data.

- 2. Issue the statement by sending it to the server. The server will execute the statement and generate a result.

- 3. Process the statement result. This depends on what type of statement you issued. For example, a SELECT statement returns rows of data for you to process. An INSERT statement does not.

The MySQL client library includes two sets of routines for statement execution. The first set is based on sending each statement as a string to the server and retrieving the results with all columns returned in string format. The second set is based on a binary protocol that enables non-string data values to be sent and returned in native format without conversion to and from string format.

This section discusses the original method for processing SQL statements. Section 7.9, “Using Server-Side Prepared Statements,” covers the binary protocol.

One factor to consider in constructing statements is which function to use for sending them to the server. The more general statement-issuing routine is mysql_real_query(). With this routine, you provide the statement as a counted string (a string plus a length). You must keep track of the length of your statement string and pass that to mysql_real_query(), along with the string itself. Because the statement is treated as a counted string rather than as a null-terminated string, it may contain anything, including binary data or null bytes.

The other statement-issuing function, mysql_query(), is more restrictive in what it allows in the statement string but often is easier to use. Any statement passed to mysql_query() should be a null-terminated string. This means the statement text cannot contain null bytes because those would cause it to be interpreted erroneously as shorter than it really is. Generally speaking, if your statement can contain arbitrary binary data, it might contain null bytes, so you shouldn’t use mysql_query(). On the other hand, when you are working with null-terminated strings, you have the luxury of constructing statements using standard C library string functions that you’re probably already familiar with, such as strcpy() and sprintf().

Another factor to consider in constructing statements is whether you need to perform any character-escaping operations. This is necessary if you want to construct statements using values that contain binary data or other troublesome characters, such as quotes or

