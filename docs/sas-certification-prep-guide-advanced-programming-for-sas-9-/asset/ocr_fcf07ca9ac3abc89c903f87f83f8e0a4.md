Once you have the data in the proper format, you can use the CNTLIN= option to create the format. The first PROC FORMAT step creates a format from the data set Sasuser.Aports. The second PROC FORMAT step documents the new format.

```
proc format library=sasuser cntlin=sasuser.aports;
run;
```

```
proc format library=sasuser fmtlib;
select $Airport;
run;
```

The first few lines of the output are shown below.

# Table 17.4 Partial SAS Output

| FORMAT NAME : $AIRPORT LENGTH: 22 NUMBER OF VALUES: 52 MIN LENGTH: 1 MAX LENGTH: 40 DEFAULT LENGTH: 22 FUZZ: 0 |
|---|
| START END LABEL (VER. V7|V8 21OCT2002:14:13:14) |
| AKL .AKL Auckland |
| AMS AMS Amsterdam |
| ANC ANC Anchorage, AK |
| ARN ARN Stockholm |
| ATH ATH Athens (Athinai) |
| BHM BHM Birmingham, AL |
| BKK BKK Bangkok |

# Apply the Format

Consider the format that is applied to the data set Sasuser.Cargo99. The following PROC PRINT code assigns the $AIRPORT. format to both the Dest and Origin variables:

```
proc print data=sasuser.cargo99 (obs=5);
var origin dest cargorev;
format origin dest $airport.;
run;
```

| Obs | Origin | Dest | CargoRev |
|---|---|---|---|
| 1 | RDU | LHR | $111,720.00 |
| 2 | RDU | LHR | $109,270.00 |
| 3 | RDU | LHR | $109,270.00 |
| 4 | RDU | LHR | $116,130.00 |
| 5 | RDU | LHR | $108,290.00 |