# SAS Log Results

```
create table DICTIONARY.OPTIONS
(
    optname char(32) label='Option Name',
    setting char(1024) label='Option Setting',
    optdesc char(160) label='Option Description',
    level char(8) label='Option Location'
);
```

Note: The information contained in dictionary tables is also available to DATA and PROC steps outside the SQL procedure. Referred to as dictionary views, each view is prefaced with the letter "V" and may be shortened with abbreviated names. Dictionary view can be accessed by referencing the view by its name in the SASHELP library. See the SAS Procedures Guide for further details on accessing and using dictionary views in the SASHELP library.

# Dictionary Table Column Names

To help become familiar with each dictionary table's and dictionary view's column names and their definitions, the following table identifies each unique column name, type, length, format, informat, and label.

| Column | Type | Length | Format | Informat | Label |
|---|---|---|---|---|---|
| Libname | char | 8 | | | Library Name |
| Memname | char | 32 | | | Member Name |
| Memtype | char | 8 | | | Member Type |
| Objname | char | 32 | | | Object Name |
| Objtype | char | 8 | | | Object Type |
| Objdesc | char | 256 | | | Description |
| Created | num | | DATETIME. | DATETIME. | Date Created |
| Modified | num | | DATETIME. | DATETIME. | Date Modified |
| Alias | char | 8 | | | Object Alias |