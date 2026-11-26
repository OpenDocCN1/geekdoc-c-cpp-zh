Syntax, DO group:

```
DO;
SAS statements
END;
```

+   - The DO statement begins DO-group processing.
+   - SAS statements between the DO and END statements are called a DO group and are executed as a unit.
+   - The END statement terminates DO-group processing.
+   - Tip: You can nest DO statements within DO groups.

You can use DO groups in IF-THEN/ELSE statements and SELECT groups to execute many statements as part of the conditional action.

# Example: DO and END Statements

In this simple DO group, the statements between DO and END are performed only when TotalTime is greater than 800. If TotalTime is less than or equal to 800, statements in the DO group are not executed, and the program continues with the assignment statement that follows the appropriate ELSE statement.

```
data work.stresstest;
   set cert.tests;
   TotalTime=(timemin*60)+timesec;
   retain SumSec 5400;
   sumsec+totaltime;
   length TestLength $6 Message $20;
   if totaltime=800 then
   do;
      TestLength='Long';
      message='Run blood panel';
   end;
   else if 750<=totaltime<800 then TestLength='Normal';
   else if totaltime<750 then TestLength='Short';
   run;
   proc print data=work.stresstest;
   run;
```