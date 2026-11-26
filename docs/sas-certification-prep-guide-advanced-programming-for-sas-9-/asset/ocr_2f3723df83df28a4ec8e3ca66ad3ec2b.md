Note: The SORTCUT= system option is not available in the z/OS operating environment.

General form, SORTCUT= system option:

```
OPTIONS SORTCUT=n | nK | nM | nG | MIN | MAX | hexX;
```

where

```
n | nK | nM | nG
```

specifies the number of observations.

MIN

specifies 0 observations.

MAX

specifies the maximum number of observations.

hexX

specifies the number of observations in hexadecimal notation.

Note: To determine the maximum value for SORTCUT=, see the SAS documentation for your operating environment.

The default value of the SORTCUT= system option is 0.

# Using the SORTNAME= System Option

The SORTNAME= option specifies the host sort utility that will be used if the value of SORTPGM= is BEST or HOST.

Note: The SORTNAME= system option is not available in the Windows operating environment.

General form, SORTNAME= option:

```
OPTIONS SORTNAME=host-sort-utility name;
```

where

```
host-sort-utility name
```

is the name of a valid sort host utility.

# Example

When you specify SORTPGM=BEST, SAS uses the value of the SORTCUT= and SORTCUTP= options to determine whether to use the host sort or the SAS sort. If you specify values for both the SORTCUT= and SORTCUTP= options, and if either condition is true, SAS chooses the host sort.

In the program below, if the size of the SAS data set Company Orders is larger than 10,000 bytes, the host sort utility, Syncsort, will be used instead of the SAS sort utility.

```
options sortpgm=best sortcutp=10000
sortname=syncsort;
```

```
proc sort data=company.orders out=company.deliveries;
by delivery_date;
run;
```