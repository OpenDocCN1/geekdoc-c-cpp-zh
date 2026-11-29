# ### SAS Help view

```
```
TITLE 'SASHELP.VGOPT';
CREATE view sashelp.vgopt as
SELECT *
FROM dictionary.goptions;

TITLE ' SASHELP.VALLOPT ';
CREATE view sashelp.vallopt as
SELECT *
FROM DICTIONARY.OPTIONS
UNION
SELECT *
FROM DICTIONARY.GOPTIONS;
```
```

# ## INDEXES

# ### Table description

| Variable | Type | Label |
|---|---|---|
| libname | char(8) | label='Library Name' |
| memname | char(32) | label='Member Name' |
| memtype | char(8) | label='Member Type' |
| name | char(32) | label='Column Name' |
| idxusage | char(9) | label='Column Index Type' |
| idxname | char(32) | label='Index Name' |
| indxpos | num | label='Position of Column in Concatenated Key' |
| nomiss | char(3) | label='Nomiss Option' |
| unique | char(3) | label='Unique Option' |

# ### SAS Help view

```
```
TITLE 'SASHELP.VINDEX ';
CREATE view sashelp.vindex as
SELECT *
FROM dictionary.indexes;
```
```

# ## LIBNAMES—new to SAS Version 9

# ### Table description

| Variable | Type | Label |
|---|---|---|
| libname | char(8) | label='Library Name' |
| engine | char(8) | label='Engine Name' |
| path | char(1024) | label='Path Name' |
| level | num | label='Library Concatenation Level' |
| fileformat | char(8) | label='Default File Format' |
| readonly | char(3) | label='Read-only?' |
| sequential | char(3) | label='Sequential?' |