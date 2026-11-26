The following sample code creates a data set named Sales, specifies the MPRINT option, and references the Prtlast macro:

```
data sales;
 price_code=1;
 run;
 options mprint;
 %prtlast
```

The messages that are written to the SAS log show the text that is sent to the compiler. Notice that the macro variable reference (&&SYSLLAST) is resolved to the value Work.Sales in the MPRINT messages that are written to the SAS log.

# Table 11.3 SAS Log

```
101  %prtlast
MPRINT(PRTLAST):   proc print data=WORK.SALES (obs=5);
MPRINT(PRTLAST):   title *Listing of WORK.SALES*;
MPRINT(PRTLAST):   run;
NOTE: There were 1 observations read from the dataset WORK.SALES.
NOTE: PROCEDURE PRINT used:
      real time           0.04 seconds
      cpu time            0.04 seconds
```

# The MLOGIC Option

Another system option that might be useful when you debug your programs is the MLOGIC option. The MLOGIC option prints messages that indicate macro actions that were taken during macro execution.

General form, MLOGIC | NOMLOGIC option:

```
OPTIONS MLOGIC | NOMLOGIC;
```

where

NOMLOGIC

is the default setting, and specifies that messages about macro actions are not printed to the SAS log during macro execution.

MLOGIC

specifies that messages about macro actions are printed to the log during macro execution.

When the MLOGIC system option is in effect, the information that is displayed in SAS log messages includes

+   * the beginning of macro execution
+   * the values of macro parameters at invocation
+   * the execution of each macro program statement
+   * whether each %IF condition is true or false
+   * the end of macro execution.