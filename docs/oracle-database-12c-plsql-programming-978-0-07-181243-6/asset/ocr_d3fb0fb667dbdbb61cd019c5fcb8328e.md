# Editing SQL Statements with SQL*Plus

You can edit your current SQL statements from within SQL*Plus by using EDIT. SQL*Plus preconfigures itself to launch Notepad when you type EDIT or the shorthand ED in any Windows installation of Oracle Database.

Although the EDIT command points to Notepad when you're working in Windows, it isn't configured by default in Linux or Unix. You have to set the editor for SQL*Plus when running on Linux or Unix. Refer to the "Working in the SQL*Plus Environment" section earlier in the appendix for details about setting up the editor.

Assuming you've configured the editor, you can edit the last SQL statement by typing EDIT like this (or you can use ED):

```
SQL> EDIT
```

The temporary contents of any SQL statement are stored in the afiedt.buf file by default. After you edit the file, you can save the modified statement into the buffer and rerun the statement. Alternatively, you can save the SQL statement as another file.

# Rerunning SQL*Plus SQL Statements from the Buffer

After you edit a SQL statement, SQL*Plus automatically lists it for you and enables you to rerun it. Use a forward slash (/) to run the last SQL statement from the buffer. The semicolon at the end of your original SQL statement isn't stored in the buffer; it's replaced by a forward slash. If you add the semicolon back when you edited the SQL statement, you would see something like the following with the semicolon at the end of the last line of the statement:

```
SQL> EDIT
Wrote file afiedt.buf
1* SELECT 'Hello World' AS statement FROM dual;
```

A forward slash can't rerun this from the buffer because the semicolon is an illegal character. You would get an error like this:

```
SQL> /
SELECT 'Hello World' AS statement FROM dual; *
ERROR at line 1:
ORA-00911: invalid character
```

To fix this error, you should re-edit the buffer contents and remove the semicolon. The forward slash would then run the statement.

Some SQL statements have so many lines that they don't fit on a single page in your terminal or shell session. In these cases, you can use the LIST command (or simply a lowercase l or uppercase L) to see only a portion of the current statement from the buffer. The LIST command by itself reads the buffer contents and displays them with line numbers at the SQL prompt.

If you're working with a long PL/SQL block or SQL statement, you can inspect ranges of line numbers with the following syntax:

```
SQL> LIST 23 32
```