+   a. SAS continues processing the step.
+   b. SAS continues to process the step, and the SAS log displays messages about the error.
+   c. SAS stops processing the step in which the error occurred, and the SAS log displays messages about the error.
+   d. SAS stops processing the step in which the error occurred, and the Output window displays messages about the error.

4. A syntax error occurs during the following actions:

+   a. Some data values are not appropriate for the SAS statements that are specified in a program.
+   b. The form of the elements in a SAS statement is correct, but the elements are not valid for that usage.
+   c. Program statements do not conform to the rules of the SAS language.
+   d. None of the above.

5. How can you tell whether you have specified an invalid option in a SAS program?

+   a. A SAS log message indicates an error in a statement that seems to be valid.
+   b. A SAS log message indicates that an option is not valid or not recognized.
+   c. The message PROC STEP running or DATA STEP running appears at the top of the active window.
+   d. You cannot tell until you view the output from the program.

6. Which of the following programs contains a syntax error?

+   a. proc sort data=cert.mysales;
+   by region;
+   run;
+   b. dat work.mysales;
+   set cert.sales17;
+   where sales<5000;
+   run;
+   c. proc print data=work.mysales label;
+   label region='Sales Region';
+   run;
+   d. None of the above.

7. What should you do after submitting the following program in the Windows or UNIX operating environment?

```
proc print data=mysales;
where state='NC';
run;
```

+   a. Submit a RUN statement to complete the PROC step.
+   b. Recall the program. Then add a quotation mark and resubmit the corrected program.
+   c. Cancel the submitted statements. Then recall the program, add a quotation mark, and resubmit the corrected program.
+   d. Recall the program. Then replace the invalid option and resubmit the corrected program.