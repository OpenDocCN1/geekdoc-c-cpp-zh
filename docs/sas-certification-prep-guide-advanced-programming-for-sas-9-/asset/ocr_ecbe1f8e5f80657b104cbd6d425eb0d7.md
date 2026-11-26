value of a macro variable during the execution of a DATA step or a PROC SQL step.
The SYMGET function can also be used to obtain the value of a macro variable
during the execution of an SCL program.

+   7. Which of the following correctly creates a macro variable in a PROC SQL step?
+   a. call symput(daily_fee, put(fee,days, dollar8.);
+   b. %let daily_fee=put(fee/days, dollar8.);
+   c. select fee/days format=dollar8.
+   into :daily_fee from sasuser.all;
+   d. select fee/days format=dollar8.
+   into daily_fee from sasuser.all;

Correct answer: c
To create a macro variable during the execution of a PROC SQL step, use the INTO
clause of the SELECT statement. In the INTO clause, you precede the name of the
macro variable with a colon.

8. According to the global symbol table shown here, what value will a reference to
&&teach&crs resolve to?

| Global Symbol Table |
|---|
| TEACH1 | Hollis, Dr. George |
| TEACH2 | Wickam, Dr. Alice |
| TEACH3 | Forest, Mr. Peter |
| CRS | 3 |

+   a. &TEACH3
+   b. TEACH3
+   c. Forest, Mr. Peter
+   d. none of the above

Correct answer: c
You can use multiple ampersands to delay the resolution of a macro variable
reference. You can also combine macro variable references in order to create new
tokens. In this example, the reference &&teach&crs resolves to &teach3 on the
first scan. On the next scan, &teach3 resolves to Forest, Mr. Peter.

+   9. Which of the following statements correctly creates a DATA step variable named
+   Price and assigns to it the value of the macro variable daily_fee during DATA
+   step execution?
+   a. price=daily_fee;
+   b. price=symget(daily_fee);
+   c. price=symget('daily_fee');
+   d. price=symget("daily_fee");