![](bbox=[0.215, 0.078, 0.745, 0.185])

In the following INFILE statement, temp is an arbitrarily named placeholder, not an actual filename or a file ref that had been assigned to a file previously. The FILEVAR= variable nextfile contains the name of the raw data file to be read (for example, Month9.dat, Month10.dat, or Month11.dat). A RUN statement is not included because the program is not complete.

```
data work.quarter;
infile temp filevar=nextfile;
input Flight $ Origin $ Dest $
    Date : date9. RevCargo : comma15.2;
```

# Table 14.5 Raw Data File Month9.dat (first five records)

-----+----10-----+----20-----+----30-----+----40
IA10200 SYD HKG 01SEP2000 $189,441.00
IA10201 SYD HKG 01SEP2000 $175,473.00
IA10300 SYD CBR 01SEP2000 $1,370.00
IA10301 SYD CBR 01SEP2000 $710.00
IA10302 SYD CBR 01SEP2000 $1,210.00

# Table 14.6 Raw Data File Month10.dat (first five records)

-----+----10-----+----20-----+----30-----+----40
IA10200 SYD HKG 01OCT2000 $182,457.00
IA10201 SYD HKG 01OCT2000 $160,923.00
IA10300 SYD CBR 01OCT2000 $1,030.00
IA10301 SYD CBR 01OCT2000 $870.00
IA10302 SYD CBR 01OCT2000 $770.00

# Table 14.7 Raw Data File Month11.dat (first five records)

-----+----10-----+----20-----+----30-----+----40
IA10200 SYD HKG 01NOV2000 $176,637.00
IA10201 SYD HKG 01NOV2000 $164,997.00
IA10300 SYD CBR 01NOV2000 $1,243.00
IA10301 SYD CBR 01NOV2000 $1,230.00
IA10302 SYD CBR 01NOV2000 $790.00

Note: You can also use multiple INFILE statements or operating system techniques to combine raw data files. However, this chapter discusses only the FILENAME statement and the INFILE statement with the FILEVAR= option.