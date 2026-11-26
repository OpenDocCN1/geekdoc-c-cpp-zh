General form, dot notation method calls:

```
object.method(<argument_tag-I: value-I<, ...argument_tag-n: value-n>>);
```

where
object
specifies the variable name for the DATA step component object.
method
specifies the name of the method to invoke.
argument-tag
identifies the arguments that are passed to the method.
value
specifies the argument value.

A key is defined by passing the key variable name to the DEFINEKEY method. Data is defined by passing the data variable name to the DEFINEDATA method. When all key and data variables are defined, the DEFINEDONE method is called. Keys and data can consist of any number of character or numeric DATA step variables.

The following code initializes the key variable QtrNum and the data variable GoalAmount.

```
data work.difference (drop= goalamount);
   length goalamount 8;
   if _N_ = 1 then do;
      declare hash goal();
      goal.definekey ("QtrNum");
      goal.definedata ("GoalAmount*");
      goal.definedone();
```

# Using the Call Missing Routine

The hash object does not assign values to key variables, and the SAS compiler cannot detect the implicit key and data variable assignments done by the hash object. Therefore, if no explicit assignment to a key or data variable appears in the program, SAS issues a note stating that the variables are uninitialized.

To avoid receiving these notes, use the CALL MISSING routine with the key and data variables as parameters. The CALL MISSING routine assigns a missing value to the specified character or numeric variables.

```
data Work.Difference (drop= goalamount);
   length GoalAmount 8;
   if _N_ = 1 then do; declare hash goal ();
      goal.definekey("QtrNum");
      goal.definedata("GoalAmount*");
      goal.definedone();
      call missing(qtrnum, goalamount);
```

Note: Another way to avoid receiving notes stating that the variables are uninitialized is to provide an initial assignment statement that assigns a missing value to each key and data variable.