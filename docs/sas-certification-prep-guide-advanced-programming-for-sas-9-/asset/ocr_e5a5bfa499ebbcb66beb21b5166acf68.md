d. proc sql;
   select * from sasuser.payrollmaster
   into view sasuser.newview;

Correct answer: c

You use the CREATE VIEW statement to create a view. The keywords CREATE VIEW are followed by the name of the view and the keyword AS.

4. Which of the following PROC SQL steps enables you to see a description of the view definition?

+   a. proc sql;
+      select * from sasuser.payrollmasterv;
+   
+   b. proc sql;
+      describe view sasuser.payrollmasterv;
+   
+   c. proc sql;
+      list sasuser.payrollmasterv;
+   
+   d. proc sql;
+      contents view=sasuser.payrollmasterv;

Correct answer: b

The DESCRIBE VIEW statement displays the view definition in the SAS log.

5. Which PROC SQL step correctly references the view Data.Empview?

+   a. proc sql;
+      select *
+      from data.empview;
+   
+   b. proc sql;
+      select *
+      from view data.empview;
+   
+   c. proc sql;
+      select view *
+      from data.empview;
+   
+   d. proc sql;
+      select *
+      from data
+      where view='empview';

Correct answer: a

A view can be used in a PROC SQL step just as you would use an actual SAS table.

6. Which of the following PROC SQL steps correctly embeds a LIBNAME statement with a view definition?

+   a. proc sql;
+      insert into sasuser.newview
+      select * from airline.supervisors
+      libname airline 'c:\mysq1';
+   
+   b. proc sql;
+      create view sasuser.newview as