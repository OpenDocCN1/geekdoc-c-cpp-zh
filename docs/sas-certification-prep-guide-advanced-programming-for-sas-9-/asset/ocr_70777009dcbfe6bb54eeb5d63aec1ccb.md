```
run;
%mend hex;
```

```
d. %macro hex(start=1, stop=10, incr=1);
$local i;
data _null_;
$do i=&start to &stop by &incr;
value=i;
put "Hexadecimal form of &i is " value hex6.;
&end;
run;
%mend hex;
```

10. When you submit a call to a compiled macro, what happens?

+   a. First, the macro processor checks all macro programming statements in the macro for syntax errors.
+   Then the macro processor executes all statements in the macro.
+   
+   b. The macro processor executes compiled macro programming statements.
+   Then any SAS programming language statements are executed by the macro processor.
+   
+   c. First, all compiled macro programming statements are executed by the macro processor.
+   After all macro statements have been processed, any SAS language statements are passed back to the input stack in order to be passed to the compiler and then executed.
+   
+   d. The macro processor executes compiled macro statements.
+   If any SAS language statements are encountered, they are passed back to the input stack.
+   The macro processor pauses while those statements are passed to the compiler and then executed.
+   Then the macro processor continues to repeat these steps until it reaches the
+   %MEND statement.