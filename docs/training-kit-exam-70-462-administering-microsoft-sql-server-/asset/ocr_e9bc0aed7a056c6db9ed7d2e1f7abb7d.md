**MORE INFO DBCC CHECKDB**
You can learn more about DBCC CHECKDB at http://msdn.microsoft.com/en-us/library/ms176064(SQL.110).aspx.

+   **DBCC CHECKFILEGROUP** Verifies the allocation and structural integrity of indexed views and tables in a specific filegroup. The user must be a member of the sysadmin fixed server role or the db_owner fixed database role.

+   **DBCC CHECKIDENT** Verifies and, if necessary, changes the identity value for a specific table. The user must be a member of the sysadmin fixed server role or the db_owner or db_ddladmin fixed database roles.

+   **DBCC CHECKTABLE** Verifies the integrity of all pages and structures that make up a table or indexed view. The user must be a member of the sysadmin fixed server role or the db_owner or db_ddladmin fixed database roles.

**EXAM TIP**
Be familiar with the functionality of DBCC CHECKDB prior to taking the 70-462 exam.

# Miscellaneous Statements

Miscellaneous DBCC statements, their functions, and the permissions required to run them are as follows:

+   **DBCC dllname (FREE)** Unloads a specific extended stored procedure DLL from memory. The user must be a member of the sysadmin fixed server role or the db_owner fixed database role.

+   **DBCC FREESESSIONCACHE** Flushes the distributed query connection cache. The user must be a member of the sysadmin fixed server role.

+   **DBCC FREESYSTEMCACHE** Flushes all unused cache entries from all caches. Access requires the ALTER SERVER STATE permission.

+   **DBCC HELP** Provides information on a specific DBCC command. The user must be a member of the sysadmin fixed server role.

+   **DBCC TRACEOFF** Disables specific trace flags. The user must be a member of the sysadmin fixed server role.

+   **DBCC TRACEON** Enables specific trace flags. The user must be a member of the sysadmin fixed server role.

**MORE INFO DBCC**
You can learn more about DBCC at http://msdn.microsoft.com/en-us/library/ms188796(SQL.110).aspx.