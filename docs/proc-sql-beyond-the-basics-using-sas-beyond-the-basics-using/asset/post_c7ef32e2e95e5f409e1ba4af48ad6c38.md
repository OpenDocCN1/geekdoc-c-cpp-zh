
## Table 2.2: DICTIONARY Tables and SASHELP Views

| DICTIONARY Table | SASHELP View | Purpose |
|---|---|---|
| CATALOGS | VCATALG | Provides information about SAS catalogs. |
| CHECK_CONSTRAINTS | VCHKCON | Provides check constraints information. |
| COLUMNS | VCOLUMN | Provides information about column in tables. |
| CONSTRAINT_COLUMN_USAGE | VNCOLU | Provides column integrity constraints information. |
| CONSTRAINT_TABLE_USAGE | VCNTABU | Provides information related to tables with integrity constraints defined. |
| DATAITEMS | VDATAIT | Provides information about known data items. |
| DESTINATIONS | VDEST | Provides information about known ODS destinations. |
| DICTIONARIES | VDICTNRY | Provides information about all the DICTIONARY tables. |
| ENGINES | VENGINE | Provides information about known SAS engines available to the session. |
| EXTFILES | VEXTFL | Provides information related to external files. |
| FILTERS | VFILTER | Provides information about known filters. |
| FORMATS | VFORMAT | Provides information related to defined formats and informats. |
| FUNCTIONS | VFUNC | Provides information about all known functions. |
| GOPTIONS | VGOPT | Provides information about currently defined SAS/GRAPH software graphics options. |
| INDEXES | VINDEX | Provides information related to defined indexes. |
| INFOMAPS | VINFOMAP | Provides information about all known information maps. |
| LIBNAMES | VLIBNAM | Provides information related to defined SAS data libraries. |
| MACROS | VMACRO | Provides information related to any defined macros. |
| MEMBERS | VMEMBER | Provides information related to objects currently defined in SAS data libraries. |
| OPTIONS | VOPTION | Provides information related to SAS system options. |
| PROMPTS | VPROMPT | Provides information about all known SAS/GRAPH prompts. |
| PROMPTSXML | VPRXML | Provides information about all known XML prompts. |
| REFERENTIAL_CONSTRAINTS | VREFCON | Provides information related to tables with referential constraints. |
| REMEMBER | VREMEMB | Provides information about all known remembered text. |
| STYLES | VSTYLE | Provides information related to select ODS styles. |
| TABLES | VTABLE | Provides information related to currently defined tables. |
| TABLE_CONSTRAINTS | VTABCON | Provides information related to tables containing integrity constraints. |
| TITLES | VTITLE | Provides information related to currently defined titles and footnotes. |
| VIEWS | VVIEW | Provides information related to currently defined data views. |

## Displaying Dictionary Table Definitions

You can view a dictionary table's definition and enhance your understanding of each table's contents by specifying a DESCRIBE TABLE statement. The results of the statements used to create each dictionary table can be displayed in the SAS log. For example, a DESCRIBE TABLE statement is illustrated below to display the CREATE TABLE statement used in building the OPTIONS dictionary table containing current SAS system option settings.

### SQL Code

```
PROC SQL;
  DESCRIBE TABLE
    DICTIONARY.OPTIONS;
QUIT;
```

### SAS Log Results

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

## Dictionary Table Column Names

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

### Table 2.4: DICTIONARY.COLUMNS or SASHELP.VCOLUMN

| Column | Type | Length | Label |
|---|---|---|---|
| Libname | char | 8 | Library Name |
| Memname | char | 32 | Member Name |
| Memtype | char | 8 | Member Type |
| Name | char | 32 | Column Name |
| Type | char | 4 | Column Type |
| Length | num | | Column Length |
| Npos | num | | Column Position |
| Varnum | num | | Column Number in Table |
| Label | char | 256 | Column Label |
| Format | char | 16 | Column Format |
| Informat | char | 16 | Column Informat |
| Idxusage | char | 9 | Column Index Type |

### Table 2.5: DICTIONARY.EXTFILES or SASHELP.VEXTFL

| Column | Type | Length | Label |
|---|---|---|---|
| Fileref | char | 8 | Fileref |
| Xpath | char | 1024 | Path Name |
| Xengine | char | 8 | Engine Name |

### Table 2.6: DICTIONARY.INDEXES or SASHELP.VINDEX

| Column | Type | Length | Label |
|---|---|---|---|
| Libname | char | 8 | Library Name |
| Memname | char | 32 | Member Name |
| Memtype | char | 8 | Member Type |
| Name | char | 32 | Column Name |
| Idxusage | char | 9 | Column Index Type |
| Idxname | char | 32 | Index Name |
| Idxpos | num | | Position of Column in Concatenated Key |
| Nomiss | char | 3 | Nomiss Option |
| Unique | char | 3 | Unique Option |

### Table 2.7: DICTIONARY.MACROS or SASHELP.VMACRO

| Column | Type | Length | Label |
|---|---|---|---|
| Scope | char | 9 | Macro Scope |
| Name | char | 32 | Macro Variable Name |
| Offset | num | | Offset into Macro Variable |
| Value | char | 200 | Macro Variable Name |

### Table 2.8: DICTIONARY.MEMBERS or SASHELP.VMEMBER

| Column | Type | Length | Label |
|---|---|---|---|
| Libname | char | 8 | Library Name |
| Memname | char | 32 | Member Name |
| Memtype | char | 8 | Member Type |
| Engine | char | 8 | Engine Name |
| Index | char | 32 | Indexes |
| Path | char | 1024 | Path Name |

### Table 2.9: DICTIONARY.OPTIONS or SASHELP.VOPTION

| Column | Type | Length | Label |
|---|---|---|---|
| Optname | char | 32 | Option Name |
| Setting | char | 1024 | Option Setting |
| Optdesc | char | 160 | Option Description |
| Level | char | 8 | Option Location |

### Table 2.10: DICTIONARY.TABLES or SASHELP.VTABLE

| Column | Type | Length | Format | Informat | Label |
|---|---|---|---|---|---|
| Libname | char | 8 | | | Library Name |
| Memname | char | 32 | | | Member Name |
| Memtype | char | 8 | | | Member Type |
| Memlabel | char | 256 | | | Dataset Label |
| Typemem | char | 8 | | | Dataset Type |
| Crdate | num | | DATETIME. | DATETIME. | Date Created |
| Modate | num | | DATETIME. | DATETIME. | Date Modified |
| Nobs | num | | | | # of Obs |
| Obslen | num | | | | Obs Length |
| Nvar | num | | | | # of Variables |
| Protect | char | 3 | | | Type of Password Protection |
| Compress | char | 8 | | | Compression Routine |
| Encrypt | char | 8 | | | Encryption |
| Npage | num | | | | # of Pages |
| Pcompress | num | | | | % Compression |
| Reuse | char | 3 | | | Reuse Space |
| Bufsize | num | | | | Bufsize |
| Delobs | num | | | | # of Deleted Obs |
| Idxtype | char | 9 | | | Type of Indexes |
| Datatype | char | 32 | | | Data Representation |
| Reqvector | char | 24 | $HEX. | $HEX. | Requirements Vector |

### Table 2.11: DICTIONARY.TITLES or SASHELP.VTITLE

| Column | Type | Length | Label |
|---|---|---|---|
| Type | char | 1 | Title Location |
| Number | num | | Title Number |
| Text | char | 256 | Title Text |

### Table 2.12: DICTIONARY.VIEWS or SASHELP.VVIEW

| Column | Type | Length | Label |
|---|---|---|---|
| Libname | char | 8 | Library Name |
| Memname | char | 32 | Member Name |
| Memtype | char | 8 | Member Type |
| Engine | char | 8 | Engine Name |

## Accessing a Dictionary Table's Contents

The content of a dictionary table is accessed with the SQL procedure's SELECT statement FROM clause. Results are displayed as rows and columns in a table, and can be used in handling common data processing tasks including obtaining a list of allocated libraries, catalogs and data sets, as well as communicating SAS environment settings to custom software applications. Users should take the time to explore the capabilities of these read-only dictionary tables and become familiar with the type of information they provide.
