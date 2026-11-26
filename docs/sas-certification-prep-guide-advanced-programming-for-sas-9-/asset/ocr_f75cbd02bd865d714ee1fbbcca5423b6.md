+   d. options msglevel=i;
+   data flights (index=Promto);
+   set sasuser.revenue;
+   run;

+   6. Which of the following is true?
+   a. When you add observations to a data set, the index(es) are automatically updated with additional value/identifier pairs.
+   b. When you rename a variable that is used as the key variable in a simple index, you must re-create the index.
+   c. When you delete a data set, the index file remains until you delete it as well.
+   d. When you copy a data set with the COPY statement, you must also copy the index file in another step.

+   7. To create an index on an existing data set, you use
+   a. PROC DATASETS.
+   b. PROC SQL.
+   c. The DATA step with the INDEX= option, to rebuild the data set.
+   d. any of the above

+   8. Which of the following correctly creates a simple index named Origin on the Revenue data set?
+   a. proc sql;
+      create index origin on revenue(origin);
+      quit;
+   b. proc sql;
+      modify revenue;
+      index-origin;
+      quit;
+   c. proc sql data=revenue;
+      create index origin;
+      quit;
+   d. proc sql;
+      index-origin on revenue;
+      quit;

+   9. To view a list of the indexes that are associated with a data set, you use
+   a. PROC COPY or the COPY statement in PROC DATASETS.
+   b. PROC CONTENTS or the CONTENTS statement in PROC DATASETS.
+   c. The MSGLEVEL= system option and a PROC PRINT step.
+   d. any of the above

+   10. Suppose that the Sasuser.Revenue data set has a simple index named FlightID. For which of the following programs will the index be used?
+   a. proc print data=sasuser.revenue;
+      where flightid ne 'IA11200';
+      run;
+   b. data someflights;
+      set sasuser.revenue;