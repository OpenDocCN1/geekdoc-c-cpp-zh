# ## 10.3 Writing Delimited Files with the EXPORT Procedure

![](bbox=[0.15, 0.21, 0.46, 0.29])

The EXPORT procedure, like the Export Wizard, is available for Windows and UNIX operating environments. Since the Export Wizard is an interface to the EXPORT procedure, you can create the same types of files with the EXPORT procedure that you can with the Export Wizard. The advantage of using the procedure over the wizard is that you can incorporate the procedure code into existing SAS programs, and you don't need to step through all the Export Wizard windows every time you want to create a file.

**The EXPORT procedure** The general form of PROC EXPORT is

```
```
PROC EXPORT DATA = data-set OUTFILE = 'filename';
```
```

where *data-set* is the SAS data set you want to export, and *filename* is the name you make up for the output data file. The following statement tells SAS to read a temporary SAS data set named HOTELS and write a comma-delimited file named Hotels.csv in a directory named MyRawData on the C drive (Windows):

```
```
PROC EXPORT DATA = hotels OUTFILE = 'c:\MyRawData\Hotels.csv';
```
```

SAS uses the last part of the filename, called the file extension, to decide what type of file to create. You can also specify the file type by adding the DBMS= option to the PROC EXPORT statement. The following table shows the filename extensions and DBMS identifiers currently available for delimited files. If you specify the DBMS= option, then it takes precedence over the file extension.

| Type of file | Extension | DBMS Identifier |
|---|---|---|
| Comma-delimited | .csv | CSV |
| Tab-delimited | .txt | TAB |
| Space-delimited |  | DLM |

Notice that for space-delimited files, there is no standard extension so you must use the DBMS= option. The following statement, containing the DBMS= option, tells SAS to create a space-delimited file named Hotels.spc. The REPLACE option tells SAS to replace any file with the same name.

```
```
PROC EXPORT DATA = hotels OUTFILE = 'c:\MyRawData\Hotels.spc'
    DBMS = DLM REPLACE;
```
```

If you want to create a file with a delimiter other than a comma, tab, or space, then you can add the DELIMITER statement. If you use the DELIMITER statement, then it does not matter what file extension you use, or what DBMS identifier you specify, the file will have the delimiter that you specify in the DELIMITER statement. For example, the following would produce a file, Hotels.txt, that has the ampersand (&) as the delimiter:

```
```
PROC EXPORT DATA = hotels OUTFILE = 'c:\MyRawData\Hotels.txt'
    DBMS = DLM REPLACE;
    DELIMITER='&';
```
```