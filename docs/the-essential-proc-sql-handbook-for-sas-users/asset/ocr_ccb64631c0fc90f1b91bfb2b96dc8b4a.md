# ## DICTIONARY.CATALOGS

**Table description**

```
libname        char(8)    label='Library Name'
memname        char(32)   label='Member Name'
memtype        char(8)    label='Member Type'
objname        char(32)   label='Object Name'
objtype        char(8)    label='Object Type'
objdesc        num(256)   label='Object Description'
created        num        format=DATETIME label='Date Created'
modified       num        format=DATETIME informat=DATETIME label='Date Modified'
alias          char(32)   label='Object Alias'
level          num        label='Library Concatenation Level'
```

**SAS Help view:**

```
```
TITLE " SASHELP.VCATALOG" ;

CREATE view sashelp.vcatalog as
SELECT * 
FROM dictionary.catalogs;
```
```

# ## CHECK CONSTRAINTS—new to SAS Version 9

**Table description**

```
constraint_catalog   char(32) label='Constranit Catalog'
constraint_schema    char(8)  label='Constranit Schema'
constranit_name      char(32) label='Constranit Name'
check_clause         char(256) label='Check Clause'
```

**SAS Help view:**

```
```
TITLE " SASHELP.VCHKCON" ;

CREATE view sashelp.vchkcon as
SELECT * 
FROM dictionary.check_constraints;
```
```