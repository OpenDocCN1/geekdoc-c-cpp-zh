```
ODS TAGSETS.EXCELXP FILE='test.xml'
OPTIONS( SHEET_INTERVAL='bygroup' );

PROC SORT DATA=sashelp.class OUT=class;
BY age;
RUN;

PROC PRINT DATA=class;
BY age;
RUN;

ODS TAGSETS.EXCELXP CLOSE;
```

Figure 7.9 shows the output from the code above.

# Figure 7.9: Worksheet names controlled by BY group information

![](bbox=[0.08, 0.44, 0.96, 0.65])

This may not be the worksheet names you prefer though. You can use the #BYVAL1, #BYVAL2, #BYVAR1, #BYVAR2, etc. parameters in your worksheet names to create your own BY group information-based names.

```
ODS TAGSETS.EXCELXP FILE='test.xml'
OPTIONS( SHEET_INTERVAL='bygroup'
SHEET_NAME='#BYVAL1 Years Old');

PROC SORT DATA=sashelp.class OUT=class;
BY age;
```