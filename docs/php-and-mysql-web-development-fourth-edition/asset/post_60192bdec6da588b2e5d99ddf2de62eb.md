
The MySQL server understands three types of comments:

- Anything from '#' to the end of the line is treated as a comment. This syntax is the same as is used in most Unix shells and in many scripting languages, such as Perl, PHP, or Ruby.

```
# this is a single line comment
```

- Anything between '/*' and '*/' is treated as a comment. This form of comment may span multiple lines. The syntax is the same as is used in the C programming language.

```
/* this is a single line comment */
/* this is
a multiple line
comment */
```

- You can begin a comment with two dashes and a space (-- ), or two dashes and a control character such as a newline. Everything from the dashes to the end of the line is treated as a comment.

```
--
-- This is a comment
--
```

The MySQL double-dash comment style is somewhat different from the comment style of standard SQL, which begins with just two dashes and does not require the space before any following text. MySQL requires a space after the dashes as an aid for disambiguation. Statements with expressions such as 5--7 might be taken as containing a comment starting sentence otherwise. It's not likely you'd write such an expression as 5-- 7, so this is a useful heuristic. Still, it is only a heuristic, and you should take care if you import SQL code that contains double-dash comments from other database systems into MySQL.

The server ignores comments when executing statements, with the exception that it gives C-style comments that begin with '/*!' special treatment. You can 'hide' MySQL-specific keywords in C-style comments by beginning the comment with '/*!' rather than with '/*'. MySQL looks inside this special type of comment and uses the keywords, but other database servers will ignore them as part of the comment. This has a portability benefit, at least for other servers that understand C-style comments. It is possible to write code that takes advantage of MySQL-specific functions when executed by MySQL but that can be used with other database servers without modification. The following two statements are equivalent for database servers other than MySQL, but MySQL will perform an INSERT DELAYED operation for the second:

```
INSERT INTO mytbl (id,date) VALUES(13, '2008-09-28');
INSERT /*+ DELAYED */ INTO mytbl (id,date) VALUES(13, '2008-09-28');
```

C-style comments can be version-specific. Follow the opening '/*!' sequence with a five-digit version number and the server will ignore the comment unless it is at least as recent as the version named. The comment in the following SHOW STATUS statement is ignored unless the server is version 5.0.2 or higher (the server understands the GLOBAL and SESSION modifiers only as of MySQL 5.0.2):

```
SHOW /*!50000 GLOBAL */ STATUS;
```

## MySQL Program Reference

This appendix provides general information about invoking MySQL programs and describes in some detail the programs named in the following list. Each program's section includes a description of its purpose, its invocation syntax, the options it supports, and a description of any internal variables it has. Unless otherwise indicated, the program options and variables listed here are present in MySQL at least as early as MySQL 5.0.0. Changes made since then are so noted.

- **myisamchk**  
  A utility for checking and repairing MyISAM tables, performing key distribution analysis, and disabling and enabling indexes.

- **myisampack**  
  A utility for producing compressed, read-only MyISAM tables.

- **mysql**  
  An interactive program with line-editing capabilities for sending SQL statements to the MySQL server. It can also be used in batch mode to execute statements stored in a file.

- **mysql.server**  
  A script for starting and stopping the MySQL server.

- **mysql_config**  
  A utility that displays the proper flags for compiling MySQL-based programs.

- **mysql_install_db**  
  A script for initializing the server's data directory and grant tables.

- **mysqladmin**  
  A client for performing administrative operations.

- **mysqlbinlog**  
  A program for displaying binary and relay log files in text format.

- **mysqlcheck**  
  A program for checking, repairing, optimizing, and analyzing tables.

- **mysqld**  
  The MySQL server; this program must be running so that clients have access to the databases administered by the server.

- **mysqld_multi**  
  A script for starting and stopping multiple servers.

- **mysqld_safe**  
  A script for starting and monitoring the MySQL server.

- **mysqldump**  
  A client for dumping the contents of database tables.

- **mysqlhotcopy**  
  A database backup utility.

- **mysqlimport**  
  A client for loading bulk data into tables.

- **mysqlshow**  
  A client that provides information about databases or tables.

- **perror**  
  A utility that displays error code meanings.

Square brackets ([ ]) in syntax descriptions indicate optional information.

### F.1 Displaying a Program's Help Message

Each program description later in this appendix lists all options that the program currently understands. If a program doesn't seem to recognize an option listed in its description, you may have an older version of the program that precedes the addition of the option.

To get a list of supported options, check the program's help message, which provides a quick way to get information from the program itself. For the server (mysqld), invoke it with the --version and --help options; for other programs, just use --help. For example, if you're not sure how to use mysqlimport, invoke it like this for instructions:

```
% mysqlimport --help
```

The -? option is the same as --help, although your shell (command interpreter) might treat the "?" character as a filename wildcard character:

```
% mysqlimport -?
mysqlimport: No match.
```

If that happens to you, try this instead:

```
% mysqlimport -\?
```

Some options show up in help messages only under certain circumstances. For example, the SSL-related options appear only if MySQL has been compiled with SSL support, and Windows-only options such as --pipe appear only on Windows systems.

The help message from a MySQL program also displays the locations where the program looks by default for option files, and the variables that it supports.

### F.2 Specifying Program Options

Most MySQL programs understand several options that affect their operation. Options may be specified on the command line or in option files. In addition, some options may be specified by setting environment variables. Options specified on the command line take precedence over options specified any other way, and options in option files take precedence over environment variable values.

Most options have both a long (full-word) form and a short (single-letter) form. The --help and -? options just described are an example of this. Long-form options that are followed by a value should be given in --name=val or --name val format, where name is the option name and val is its value. If a short-form option is followed by a value, in most cases the option and the value may be separated by whitespace. For example, when you specify a username, --u sampadm is equivalent to -u sampadm. The -p (password) option is an exception; the password value is optional but if given must follow the -p with no intervening space.

Option names are case sensitive. For example, the myisamchk program supports both --help and --HELP, and the two options are slightly different.

Option values may or may not be case sensitive. For example, values such as usernames and passwords are case sensitive, but the value for the --protocol option is not case sensitive. To make a TCP/IP connection, --protocol=tcp and --protocol=TCP are equivalent.

Many options are “boolean” and have a value of on or off. Such options have a base form, and a standard set of related forms are recognized, as shown in the following table.

| Option | Meaning |
| :--- | :--- |
| --name | Base option form; enables the option |
| --enable-name | --enable- prefix; enables the option |
| --disable-name | --disable- prefix; disables the option |
| --skip-name | --skip- prefix; disables the option |
| --name=1 | =1 suffix; enables the option |
| --name=0 | =0 suffix; disables the option |
