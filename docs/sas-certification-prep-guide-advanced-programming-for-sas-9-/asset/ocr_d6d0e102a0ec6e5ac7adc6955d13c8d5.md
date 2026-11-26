General form, PROC FORMAT with FMTLIB and the SELECT and EXCLUDE statements:

```
PROC FORMAT LIB=library FMTLIB;
SELECT format-name;
EXCLUDE format-name;
```

RUN;
where
library
is the name of the library where the formats are stored. If you do not specify the LIB= option,
formats in the Work library are listed.
format-name
is the name of the format that you want to select or exclude.

# Example

The following code displays only the documentation for the $ROUTES. format. Notice that you do not use a period at the end of the format name when you specify the format in the SELECT statement.

```
libname library 'c:\sas\nwfmt';
proc format library library fmtlib;
select $routes;
run;
```

# Table 17.1 SAS Output

| START | END | LABEL |
|---|---|---|
| | | Missing |
| Route1 | Route1 | Zone 1 |
| Route2 | Route4 | Zone 2 |
| Route5 | Route7 | Zone 3 |
| **OTHER** | **OTHER** | Unknown |

If you specify more than one format on the SELECT or EXCLUDE statement, separate each format name with a space as follows:
select $routes newdate;

# Using PROC CATALOG to Manage Formats

Because formats are saved as catalog entries, you can use the CATALOG procedure to manage your formats. Using PROC CATALOG, you can