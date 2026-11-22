or state of the data files. This type of startup is useful when you need to rename the data files, change the online redo file archiving process, or perform full database recovery.

+   - Startup open does everything the mount process does, and then it continues by locating, opening, and reading the online data files and redo log files. This is the default startup operation, and you use it when opening the database for user transactions.

+   - Startup restrict lets you start the database completely but prevents users from connecting and using the database.

After reconnecting to the database if you disconnected, you can issue the startup command. If you provide a nomount or mount argument to the startup command, only those processes specified in the previous list will occur. When you provide the startup command with no argument, the default argument open is applied and the database will be immediately available for user transactions. The following demonstrates a standard startup of the database instance:

```
SQL> startup
ORACLE instance started.
Total System Global Area 1720328192 bytes
Fixed Size 2382680 bytes
Variable Size 1291846324 bytes
Database Buffers 419430400 bytes
Redo Buffers 6662288 bytes
Database mounted.
Database opened.
```

Viewing how the database moves from shutdown to nomount to mount to open is helpful. The following syntax demonstrates moving the database one step at a time from a shutdown instance to an open database:

```
SQL> startup nomount
ORACLE instance started.
Total System Global Area 1720328192 bytes
Fixed Size 2382680 bytes
Variable Size 1291846324 bytes
Database Buffers 419430400 bytes
Redo Buffers 6662288 bytes
SQL> ALTER DATABASE MOUNT;
Database altered.
SQL> ALTER DATABASE OPEN;
Database altered.
```

The preceding output demonstrates that the Oracle instance creates the shared memory segment before opening the database, even in a startup nomount operation. The memory segment is the first operation because it is the container where you store the open instance. You can use an ALTER SQL statement against the database to mount and open the database instance.