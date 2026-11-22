Output 2.2 shows the output from PROC PRINT.

# **Output 2.2: PROC PRINT rendering of SASHELP.VDEST**

| Obs | destination | style |
|---|---|---|
| 1 | LISTING | Listing |
| 2 | PDF | Pearl |
| 3 | RTF | Rtf |
| 4 | HTML | HTMLBlue |

# **Creating Output Data Sets**

You can capture the output data from nearly every procedure by using the ODS output destination. This destination is a bit different than other destinations in that it doesn’t create files that you view, it creates a SAS data set. The syntax for opening the ODS output destination is as follows:

```
ODS OUTPUT output-object-name=data-set-spec;
```

where output-object-name is the name of the output object, and data-set-spec is the output data set name and options.

The name of the output object can be acquired using ODS TRACE (see the “Displaying Output Object Information” tip for more information). Basically, you turn on ODS tracing to get the output object name and run your SAS program. The output object name will show up in the tracing information.

The data set name is arbitrary. You can specify whatever data set name you wish. You can also specify data set options in parentheses as usual.

Here is a simple example using PROC CONTENTS. The example here turns on ODS tracing to show the output object name, then runs PROC CONTENTS again to capture the output data set. In this example, we are only keeping the Variable and Type columns by using KEEP= in the output data set options.

```
/* Get the output object name */
ODS TRACE ON;
PROC CONTENTS DATA=sashelp.class;
RUN;
ODS TRACE OFF;
```

```
/* Open the Output destination and
```