
## F.13 mysqld_multi

The mysqld_multi script makes it easier to run several mysqld servers on a single host. It enables you to start or stop servers, or determine whether they are running:

```
mysqld_multi [options] command server_list
```

command is one of start, stop, or report. The server_list argument indicates which servers you want to manipulate. For further instructions on using mysqld_multi, see Section 12.11.4, “Using mysqld_multi for Server Management.”

### F.13.1 Standard Options Supported by mysqld_multi

--help --silent --verbose --password --user --version

--silent and --verbose are available as of MySQL 5.0.2.

mysqld_multi passes the --user and --password option values to mysqladmin when it needs to stop servers or determine whether they are running.

### F.13.2 Options Specific to mysqld_multi

- --config-file=file_name
  
  As of MySQL 5.0.42/5.1.18, this option is deprecated; use the standard --defaults-extra-file option instead. For earlier versions, this option names the option file from which to read to obtain options for the servers that mysqld_multi manipulates; without --config-file, mysqld_multi reads /etc/my.cnf and the .my.cnf file in your home directory to obtain server options. (mysqld_multi reads the standard option files for its own options. This option does not change that behavior.)

- --example
  
  Displays a sample option file that demonstrates option file groups suitable for use with mysqld_multi.

- --log=file_name
  
  The name of the log file where mysqld_multi should log its actions. Output is appended to the log if it already exists. The default log file is named mysqld_multi.log in the data directory. To disable logging, use --no-log.

- --mysqladmin=file_name
  
  The pathname to the mysqladmin binary you want to use. This can be useful if mysqld_multi cannot find mysqladmin by itself, or if you want to use a particular version.

- --mysqld=file_name
  
  The pathname to the mysqld binary you want to use. This can be useful if mysqld_multi cannot find mysqld by itself, or if you want to use a particular version. It is allowable to specify a pathname to mysqld or mysqld_safe as the value of this option.

- --no-log
  
  Displays log output rather than writing it to a log file. If you want to see output on the screen, you must use this option, because the default is to log to a file.

- --tcp-ip
  
  By default, mysqld_multi attempts to connect to a server using a Unix socket file. This option causes the connection attempt to use TCP/IP instead. It can be useful when a server is running but its socket file has been removed, in which case the server will be accessible only via TCP/IP.

## F.14 mysqld_safe

mysqld_safe starts the mysqld server and monitors it:

```
mysqld_safe [options]
```

If the server dies, mysqld_safe restarts it. mysqld_safe is a shell script and is available on Unix. There is also a compiled version that can be used on NetWare.

### F.14.1 Standard Options Supported by mysqld_safe

- --help
  
  --help is available as of MySQL 5.0.3.

### F.14.2 Options Specific to mysqld_safe

Options that may be used with mysqld may also be used with mysqld_safe, which simply passes them to mysqld. In addition, mysqld_safe understands the following options of its own:

- --basedir=dir_name
  
  The pathname to the MySQL base directory.

- --core-file-size=n
  
  Limits the size of core files to n bytes if the server crashes.

- --datadir=dir_name
  
  The pathname to the MySQL data directory.

- --err-log=file_name
  
  This is the old form of the --log-error option.

- --ledir=dir_name
  
  The directory in which to look for the server. (It's taken to be the location of the "libexec" directory.)

- --log-error=file_name
  
  The file to use for the error log. Relative names are interpreted with respect to the directory from which `mysqld_safe` was invoked. If this option is not specified, the default error log is `HOSTNAME.err` in the data directory, where `HOSTNAME` is the name of the current host.

- --mysqld=file_name
  
  The path to the `mysqld` program.

- --mysqld-version=suffix
  
  The value of this option is a suffix string. If the option is given, the suffix is added to the basename `mysqld`, with a dash in between, to produce the name of the server that `mysqld_safe` should start.

- --open-files-limit=n
  
  The number of file descriptors that `mysqld` should reserve.

- --pid-file=file_name
  
  The name of the `mysqld` process ID file.

- --port=port_num
  
  The port number on which the server should listen for TCP/IP connections.

- --post-open-timeout=n
  
  How long in seconds the server should wait for its TCP/IP port to become available at startup. The default is 0 (no wait). This option was introduced in MySQL 5.0.19/5.1.15.

- --skip-kill-mysqld
  
  Do not try to kill any currently running `mysqld` process before starting a new one. This can be useful if you are running multiple instances of a given `mysqld` binary. It is effective only on Linux.

- --skip-syslog
  
  Specifies that error output should not be sent to `syslog`; a log file is used instead. The default is to use a log file. This option was introduced in MySQL 5.1.20.

- --socket=file_name
  
  The pathname of the Unix socket file.

- --syslog
  
  Specifies that error output should be sent to `syslog`, for systems that have the `logger` program. This option was introduced in MySQL 5.1.20.

- --syslog-tag=tag
  
  When error output is sent to syslog, messages from mysqld_safe and mysqld are tagged with the program name as a prefix. The --syslog-tag option modifies the prefix to be mysqld_safe-tag and mysqld-tag, respectively. This option was introduced in MySQL 5.1.21.

- --timezone=tz_name
  
  Sets the server system time zone to tz_name. This might be useful if the server doesn't determine the system time zone automatically.

- --user=user_name, -user=uid
  
  The user name or numeric user ID of the account to use for running the server.

## F.15 mysqldump

The mysqldump program writes the contents of database tables into text files. These files can be used for a variety of purposes, such as database backups, moving databases to another server, or setting up a test database based on the contents of an existing database.

By default, output for each dumped table consists of a CREATE TABLE statement that creates the table, followed by a set of INSERT statements that load the contents of the table. If the --tab option is given, the table contents are written to a data file as tab-separated values, one line per row, and the table-creation SQL statement is written to a separate file.

mysqldump can be run in any of three modes:

```
mysqldump [options] db_name [tbl_name ...]
mysqldump [options] --databases db_name ...
mysqldump [options] --all-databases
```

In the first case, mysqldump dumps the named tables in the given database. If no tables are named, mysqldump dumps all tables in the database. In the second case, all arguments are taken as database names and mysqldump dumps all tables in each one. In the third case, mysqldump dumps all tables in all databases. If --databases or --all-databases is used, the output contains CREATE DATABASE IF NOT EXISTS and USE statements preceding the statements for the tables in each database.

One common way to use mysqldump is as follows:

```
% mysqldump db_name > backup_file
```

The backup file should be imported back into MySQL with mysql rather than with mysqlimport:

```
% mysql db_name < backup_file
```

mysqldump ignores and does not dump the INFORMATION_SCHEMA database, even if you name it explicitly on the command line.

### F.15.1 Standard Options Supported by mysqldump

--character-sets-dir --password --socket
--compress --pipe --user
--debug --port --verbose
--default-character-set --protocol --version
--help --set-variable
--debug-check --host
--debug-info --shared-memory-base-name

--debug-info and --debug-check are available as of MySQL 5.0.32/5.1.14 and 5.1.21, respectively.

mysqldump also supports the standard SSL options.

### F.15.2 Options Specific to mysqldump

The following options control how `mysqldump` operates. Section F.15.3, “Data Format Options for mysqldump”, describes options that may be used in conjunction with the `--tab` option to indicate the format of data files.

- --add-drop-database (boolean)
  
  Adds a DROP DATABASE IF EXISTS statement before each CREATE DATABASE statement. This option was introduced in MySQL 5.0.7.

- --add-drop-table (boolean)
  
  Adds a DROP TABLE IF EXISTS statement before each CREATE TABLE statement.

- --add-locks (boolean)
  
  Adds LOCK TABLE and UNLOCK TABLE statements around the set of INSERT statements for each table.

- --all, -a (boolean)
  
  This option is deprecated in favor of --create-options.

- --all-databases, -A (boolean)
  
  Dumps all tables in all databases. This option also causes the dump output to include CREATE DATABASE IF NOT EXISTS and USE statements for each database.

- --all-tablespaces, -Y (boolean)
  
  Dumps all tablespaces. This option was introduced in MySQL 5.1.6.

- --allow-keywords (boolean)
  
  Allows the creation of column names that are keywords.

- --apply-slave-statements (boolean)
  
  This option is used in conjunction with --dump-slave. It causes the dump output to include STOP SLAVE before the CHANGE MASTER statement and START SLAVE at the end. This option was introduced in MySQL 6.0.4.
