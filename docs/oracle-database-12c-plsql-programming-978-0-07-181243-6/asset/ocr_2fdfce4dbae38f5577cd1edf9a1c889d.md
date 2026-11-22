![](bbox=[0.265, 0.13, 0.745, 0.515])

FIGURE 10-6. Rendered page from the QueryRelationalBFI.php program

You need to connect either as the privileged sys user for a CDB:

```
SQL> sqlplus / as sysdba
```

or as the ADMIN user of the videodb PDB:

```
SQL> sqlplus videoadm@videodb AS SYSDBA
```

This will require the database administrator password. This is typically the same as the system password. Sometimes the passwords differ because a company chooses to monitor the gatekeeper more closely as a result of Sarbanes-Oxley compliance. After connecting to the sys user, you should grant the minimum necessary privilege, which is SELECT on the specific view.

The grant command is this for a CDB:

```
SQL> GRANT select ON dba_directories TO system;
```

The grant command changes for a PDB. You should grant the privilege to the ADMIN (videoadm) user of the PDB (videodb):

```
SQL> GRANT select ON dba_directories TO videoadm;
```