# Example

Suppose you want to repeat the previous example with only the MLOGIC system option in effect. This sample code creates a data set named Sales, sets the MLOGIC system option, and calls the Prtlast macro.

```
data sales;
price_code=1;
run;
options nonprint mlogic;
%prtlast
```

When this code is submitted, the messages that are written to the SAS log show the beginning and the end of macro processing.

# Table 11.4 SAS Log

```
107  %prtlast
MLOGIC(PRTLAST):  Beginning execution.
NOTE: There were 1 observations read from the dataset WORK.SALES.
NOTE: PROCEDURE PRINT used:
      real time           0.02 seconds
      cpu time            0.02 seconds
MLOGIC(PRTLAST):  Ending execution.
```

The MLOGIC option, along with the SYMBOLGEN option, is typically turned

+   - on for development and debugging purposes
+   - off when the application is in production mode.

# Comments in Macro Programs

As with any other programs, your macro programs might benefit from comments. Comments can be especially helpful if you plan to save your macros permanently or to share them with other users. You can place comments within a macro definition by using the macro comment statement.

General form, macro comment statement:

```
%*comment;
```

where
comment
can be any message. Like other SAS statements, each macro comment statement ends with a semicolon.

# Example

The following code uses macro comments to describe the functionality of the macro:

```
macro printit;
/* The value of &syslast will be substituted appropriately ;
/* as long as a data set has been created during this session. ;
```