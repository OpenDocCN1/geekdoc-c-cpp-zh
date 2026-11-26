# Quiz

Select the best answer for each question. After completing the quiz, check your answers using the answer key in the appendix.

1. Which type of integrity constraint would you place on the variable StoreID to ensure that there are no missing values and that there are no duplicate values?

+   a. UNIQUE
+   b. CHECK
+   c. PRIMARY KEY
+   d. NOT NULL

2. Which code creates an audit trail on the SAS data set Reports.Quarter1?

+   a. proc datasets nolist;
+   audit quarter1;
+   initiate;
+   quit;
+   b. proc datasets lib=reports nolist;
+   audit initiate reports.quarter1;
+   quit;
+   c. proc datasets lib=reports nolist;
+   initiate audit quarter1;
+   quit;
+   d. proc datasets lib=reports nolist;
+   audit quarter1;
+   initiate;
+   quit;

3. Which DATA step uses the transaction data set Records.Overnight to update the master data set Records.Snowfall by AccumAmt?

+   a. data records.snowfall;
+   modify records.snowfall records.overnight
+   key=accumamt;
+   run;
+   b. data records.snowfall;
+   modify records.overnight records.snowfall;
+   by accumamt;
+   run;
+   c. data records.snowfall;
+   modify records.snowfall records.overnight;
+   by accumamt;
+   run;
+   d. data records.snowfall;
+   modify records.snowfall records.overnight;
+   update accumamt;
+   run;