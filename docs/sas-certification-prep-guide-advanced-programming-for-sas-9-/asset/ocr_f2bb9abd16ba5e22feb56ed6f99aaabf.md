9. Which of the following programs correctly uses an index to combine data from two input data sets?

+   a. data work.profit;
+   set sauser.sale2000 (keep-routeid flightid date
+   revlast revbusiness revecon revcargo)
+   key=flightdate;
+   set sauser.dndner;
+   Profit-sum(revlast, revbusiness, revecon, revcargo,
+   -expenses);
+   run;

+   b. data work.profit;
+   set sauser.dndner;
+   set sauser.sale2000 (keep-routeid flightid date
+   revlast revbusiness revecon revcargo)
+   key=flightdate;
+   where routeid='0000103';
+   Profit-sum(revlast, revbusiness, revecon, revcargo,
+   -expenses);
+   run;

+   c. data work.profit;
+   set sauser.dndner;
+   set sauser.sale2000 (keep-routeid flightid date
+   revlast revbusiness revecon revcargo);
+   key=flightdate;
+   Profit-sum(revlast, revbusiness, revecon, revcargo,
+   -expenses);
+   run;

+   d. data work.profit;
+   set sauser.dndner;
+   set sauser.sale2000 (keep-routeid flightid date
+   revlast revbusiness revecon revcargo)
+   key=flightdate;
+   Profit-sum(revlast, revbusiness, revecon, revcargo,
+   -expenses);
+   run;

Correct answer: d

You use the KEY= option in a SET statement to cause SAS to use an index to combine data from multiple data sets. When the SET statement with the KEY= option executes, the program data vector must already contain a value for the indexed variable. You cannot use WHERE processing on a data set that has been read with the KEY= option within the same DATA step.

10. Which of the following statements about the _IORC_ variable is false?

+   a. It is automatically created when you use either a SET statement with the KEY= option or the MODIFY statement with the KEY= option in a DATA step.

+   b. A value of zero for _IORC_ means that the most recent SET statement with the KEY= option (or MODIFY statement with the KEY= option) did not execute successfully.