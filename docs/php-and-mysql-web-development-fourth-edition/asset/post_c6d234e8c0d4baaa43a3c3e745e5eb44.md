
version of mysqldump: --add-drop-table, --add-locks, --create-options, --disable-keys, --extended-insert, --lock-tables, --quick, and --set-charset. This option is enabled by default; use --skip-opt to disable it.

- **--order-by-primary** (boolean)

  Dumps table rows in order of the primary key or the first unique index if there is one. This produces sorted dump output for each table at a cost in performance.

- **--quick, -q** (boolean)

  By default, mysqldump reads the entire contents of a table into memory and then writes it out. This option causes each row to be written to the output as soon as it has been read from the server, which is much less memory intensive. However, if you use this option, you should not suspend mysqldump. Doing so causes the server to wait, which can interfere with other clients.

- **--quote-names, -q** (boolean)

  Quotes table and column names by enclosing them within backtick (`` ` ``) characters. This is useful if names are reserved words or contain special characters. --quote-names is enabled by default; use --skip-quote-names to disable it.

- **--replace**

  Writes REPLACE statements rather than INSERT statements.

- **--result-file**=*file_name*, **-r** *file_name*

  Write output to the named file. This option is intended for Windows, where it prevents conversion of linefeeds to carriage return/linefeed pairs.

- **--routines, -R** (boolean)

  Includes stored functions and procedures in the dump output. This option was introduced in MySQL 5.0.13.

- **--set-charset** (boolean)

  Writes a SET NAMES charset statement to the output, where charset is utf8 by default. The character set can be changed using the --default-character-set option. The --set-charset option is enabled by default; use --skip-set-charset to disable it.

- **--single-transaction** (boolean)

  This option enables consistent dumps of InnoDB and Falcon tables. The idea is that all the tables are dumped within a single transaction. mysqldump uses the REPEATABLE READ transaction isolation level to produce a consistent dump without causing other clients to block. (For non-transactional tables, changes might still occur during the dump operation.) This option disables --lock-all-tables.

- --skip-opt

  This option has the opposite effect of --opt, which is enabled by default.

- --tab=dump_dir, -T dump_dir

  This option causes mysqldump to write two files per table, using dump_dir as the location for the files. The directory must already exist. For each table tbl_name, a file dump_dir/tbl_name.txt is written containing the data from the table, and a file dump_dir/tbl_name.sql is written containing the CREATE TABLE statement for the table. You must have the FILE privilege to use this option.

  By default, data files are written as newline-terminated lines consisting of tab-separated column values. This format may be changed using the options described under Section F.15.3, "Data Format Options for mysqldump."

  The effect of --tab option can be confusing unless you understand exactly how it works:

  - Some of the files are written on the server host and some are written on the client host. dump_dir is used on the server host for the *.txt files and on the client host for the *.sql files. If the two hosts are different, the output files are created on different machines. To avoid any uncertainty about where files will be written, it is best to run mysqldump on the server host when you use this option so that all files are created on the same machine.

  - The *.txt files will be owned by the account used to run the server, and the *.sql files will be owned by you. This is a consequence of the fact that the server itself writes the *.txt files, whereas the CREATE TABLE statements are sent by the server to mysqldump, which writes the *.sql files.

- --tables

  Overrides --databases to cause any following arguments to be interpreted as table names.

- --triggers (boolean)

  Includes triggers in the dump output. Triggers are included by default; to exclude them, use --skip-triggers. This option was introduced in MySQL 5.0.11.

- --tz-utc (boolean)

  Sets the time zone to UTC after connecting to the server and include a SET TIME_ZONE='+00:00' statement in the output. The effect is to suppress conversion to and from the local time zone when dumping and reloading data so that TIMESTAMP values do not change if the reload occurs in a time zone different from the dump. This option is enabled by default but can be disabled with --skip-tz-utc. This option was introduced in MySQL 5.0.15.

- **--where=where_expr, -w where_expr**

  Dumps only rows selected by the WHERE condition given by where_expr. You should enclose the condition in quotes to prevent your command interpreter from treating it as multiple command-line arguments.

- **--xml, -X**

  Generates output in XML format rather than as a set of SQL statements.

### F.15.3 Data Format Options for mysqldump

If you specify the --tab or -T option to generate a separate data file for each table, several additional options apply. You might need to enclose the option value in appropriate quoting characters. These options are analogous to the data format options for the LOAD DATA statement. See the entry for LOAD DATA in Appendix E.

- **--fields-enclosed-by=char**

  Specifies that column values should be enclosed within the given character, usually a quote character. The default is to not enclose column values within anything. This option precedes the use of --fields-optionally-enclosed-by.

- **--fields-escaped-by=char**

  Specifies the escape character for escaping special characters. The default is no escape character.

- **--fields-optionally-enclosed-by=char**

  Specifies that column values should be enclosed within the given character, usually a quote character. The character is used for non-numeric columns. The default is to not enclose column values within anything. This option precludes the use of --fields-enclosed-by.

- **--fields-terminated-by=str**

  Specifies the column value separation character or characters to use for data files. By default, values are separated by tab characters.

- **--lines-terminated-by=str**

  Specifies the character or characters to write at the end of output lines. The default is to write newlines.

### F.15.4 Variables for mysqldump

The following mysqldump variables can be set using the instructions given in Section E.2.1.2, "Setting Program Variables."

- * max_allowed_packet

  The maximum size of the buffer used for communication between the server and the client. The default value is 24MB and the maximum is 1GB.

- * net_buffer_length

  The initial size of the buffer used for communication between the server and the client. This buffer may be expanded up to max_allowed_packet bytes long. The default value is slightly less than 1MB.

## F.16 mysqlhotcopy

The mysqlhotcopy performs efficient backups of databases and tables. It works only for MyISAM and ARCHIVE tables. mysqlhotcopy is a Perl script. It requires that you have DBI support installed (not surprising, given that it was originally written by Tim Bunce, one of the creators of DBI). mysqlhotcopy works on Unix and NetWare, but not Windows.

mysqlhotcopy connects to the server on the local host. It sends table flushing and locking statements to the server for each table to be copied, and then copies the table files to another location to make a backup. This ensures that outstanding table modifications have been flushed to disk and that the server won't try to further modify the table while it is being copied. (Essentially, mysqlhotcopy implements the protocol described in Section 14.1, “Performing Database Maintenance with the Server Running.”) This protocol serves to tell the server to leave the designated tables alone while you're working directly with the table files.)

This program can be invoked in a number of ways. The general invocation syntax is as follows:

```
mysqlhotcopy [ options ] db_name./regex/ [ new_db_name | dir_name ]
```

For example, to make a copy of the database db_name named db_name_copy under the data directory, use this command:

```
% mysqlhotcopy [ options ] db_name
```

To copy the db_name database to a directory named db_name under the /tmp directory instead, do this:

```
% mysqlhotcopy [ options ] db_name /tmp
```

More examples are provided in the online documentation, available with this command:

```
% perldoc mysqlhotcopy
```
