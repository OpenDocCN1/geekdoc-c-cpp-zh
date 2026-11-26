+   a. logical record-length files
+   b. varying record-length files
+   c. fixed record-length files
+   d. illogical record-length files

3. Which program correctly imports only the first seven observations from the external file?

+   a. 
+   ```
+   options obs=7;
+   proc import data="C:\users\test.txt"
+   out=exam
+   dbms=dlm
+   replace;
+   run;
+   proc print data=exam;
+   run;
+   ```
+   
+   b. 
+   ```
+   proc import datafile="C:\users\test.txt"
+   out=exam
+   dbms=dlm
+   replace;
+   options obs=7;
+   run;
+   proc print data=exam;
+   run;
+   ```
+   
+   c. 
+   ```
+   proc import datafile="C:\users\test.txt"
+   out=exam
+   dbms=dlm
+   replace;
+   run;
+   proc print data=exam (obs=7);
+   run;
+   ```
+   
+   d. 
+   ```
+   proc import datafile="C:\users\test.txt"
+   out=exam
+   dbms=dlm
+   replace;
+   run;
+   proc print data=exam;
+   options obs=7;
+   run;
+   ```

4. Which of the following pieces of information does SAS need in the DATA step in order to read an Excel workbook file?

+   a. a libref to reference the Excel workbook to be read
+   b. the name and location (using another libref) of the new SAS data set
+   c. the name of the Excel worksheet that is to be read
+   d. all of the above

5. Which statement should you use if you want PROC IMPORT to generate SAS variable names from the data values in the first row of an input file?

+   a. getnames=no;
+   b. datarow=1;
+   c. guessingrows=1;