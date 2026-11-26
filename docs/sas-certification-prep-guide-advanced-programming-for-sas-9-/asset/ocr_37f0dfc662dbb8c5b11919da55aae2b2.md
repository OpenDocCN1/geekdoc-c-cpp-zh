# # Avoiding Unnecessary Procedure Invocation

# ## Overview

Best practices specify that you avoid unnecessary procedure invocation. One way to do this is to take advantage of procedures that accomplish multiple tasks with one invocation.

Several procedures enable you to create multiple reports by invoking the procedure only once. These include

+   - the SQL procedure
+   - the DATASETS procedure
+   - the FREQ procedure
+   - the TABULATE procedure.

Note: BY-group processing can also minimize unnecessary invocations of procedures. To illustrate this principle, examine features of the DATASETS procedure.

# ## Executing the DATASETS Procedure

The DATASETS procedure using can use RUN-group processing to process multiple sets of statements. RUN-group processing enables you to submit groups of statements without ending the procedure.

When the DATASETS procedure executes,

+   - SAS reads the program statements that are associated with one task until it reaches a RUN statement or an implied RUN statement.
+   - SAS executes all of the preceding statements immediately, and then continues reading until it reaches another RUN statement or an implied RUN statement.

To execute the last task, you must use a RUN statement or a QUIT statement.

```
proc datasets lib=company;
   modify orders;
      rename quantity=Units_Ordered;
      format costprice-per_unit dollar13.2;
      label delivery_date='Date of Delivery';
   run;
   modify customers;
      format customer_birthdate mmddyy10.
   run;
quit;
```

You can terminate the PROC DATASETS execution by submitting

+   - a DATA statement
+   - a PROC statement
+   - a QUIT statement.