```
proc print data=example;
run;
ods html close;
```

The output with no WHERE= option is shown as Output 5.8.

# Output 5.8: How to Replay Parts of This Table?

| Sex | N Obs | Variable | N | Mean | Std Dev | Minimum | Maximum |
|---|---|---|---|---|---|---|---|
| F | 9 | Age | 9 | 13.2222222 | 1.3944334 | 11.0000000 | 15.0000000 |
| | | Height | 9 | 60.5888889 | 5.0183275 | 51.3000000 | 66.5000000 |
| | | Weight | 9 | 90.1111111 | 19.3839137 | 50.5000000 | 112.5000000 |
| M | 10 | Age | 10 | 13.4000000 | 1.6465452 | 11.0000000 | 16.0000000 |
| | | Height | 10 | 63.9100000 | 4.9379370 | 57.3000000 | 72.0000000 |
| | | Weight | 10 | 108.9500000 | 22.7271864 | 83.0000000 | 150.0000000 |

Although it might appear that this table has 6 rows and 8 columns, the internal table is not stored this way. There are two observations, one for Sex=’F’ and one for Sex=’M’. Therefore, the output from Program 5.9 is actually just the block for Sex=”F”. Furthermore, the variable that is listed here is not stored in a row of its own, but rather it’s stored as a column. Therefore, there is no way to use the _MIN_, _MAX_, or _OBS_ keywords to subset the table so that it gives information only about variable=’Height’.

The moral of the story is simple: Use these variables only when you have created the table or feel very comfortable with the layout that SAS uses to store the tabular output. You need to be able to specify the appropriate row. For some applications, sending the data to a data set via the OUTPUT destination is the more natural approach. This is especially true if the table is not easily addressed through variables with common names, such as TYPE. The OUTPUT destination is covered in Chapter 8, “Exporting to Data Sets.”