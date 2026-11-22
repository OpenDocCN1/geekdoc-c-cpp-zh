| ACCEPT | DESCRIBE | QUIT | START |
| APPEND | DISCONNECT | RECOVER | STARTUP |
| ARCHIVE LOG | EDIT | REMARK | STORE |
| ATTRIBUTE | EXECUTE | REPFOOTER | TIMING |
| BREAK | EXIT | REPHEADER | TITLE |
| BTITLE | GET | RESERVED WORDS (SQL) | UNDEFINE |
| CHANGE | HELP | RESERVED WORDS (PL/SQL) | VARIABLE |
| CLEAR | HOST | RUN | WHENEVER OSERROR |
| COLUMN | INPUT | SAVE | WHENEVER SQLERROR |
| COMPUTE | LIST | SET | XQUERY |
| CONNECT | PASSWORD | SHOW | |

You can discover more about the commands by typing help with one of the index keywords. The following demonstrates the STORE command, which lets you store the current buffer contents as a file:

```
SQL> help store
```

It displays the following:

```
STORE
```

```
-----
```

Saves attributes of the current SQL*Plus environment in a script.

```
STORE [SET] file_name[.ext] [CRE[ATE] | REP[LACE] | APP[END]]
```

This is one way to save the contents of your current SQL statement into a file. You'll see another, the SAVE command, shortly in this appendix. You might want to take a peek in the “Writing SQL*Plus Log Files” section later in this appendix if you’re experimenting with capturing the results of the HELP utility by spooling the information to a log file.

As discussed, the duration of any SQL*Plus environment variable is from the beginning to the end of any session. Define environment variables in the glogin.sql file when you want them to be available in all SQL*Plus sessions.

# Shelling Out of the SQL*Plus Environment

In cases where you don’t want to exit an interactive session of SQL*Plus, you can leave the session (known as shelling out) and run operating system commands. The HOST command lets you do that, like so:

```
SQL> HOST
```

Anything that you do inside this operating system session other than modify files is lost when you leave it and return to the SQL*Plus session. The most frequent things that most developers do in a shelled-out session are check the listing of files and rename files. Sometimes, developers make small modifications to files, exit the subshell session, and rerun the file from SQL*Plus.

You exit the operating system shell environment and return to SQL*Plus by typing EXIT.

An alternative to shelling out is to run a single operating system command from SQL*Plus. For example, you can type the following in Windows to see the contents of the directory from which you entered SQL*Plus:

```
SQL> HOST dir
```