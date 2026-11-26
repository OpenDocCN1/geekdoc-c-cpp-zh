# Macro Execution with Conditional Processing

Earlier you learned that when the macro processor receives `macro-name`, it executes compiled macro language statements such as %IF-%THEN. The values of macro variables that are used within the %IF logical expression are resolved during macro execution. The %IF logical expression is automatically evaluated.

# Example

Suppose the `Printit` macro has been compiled and has been stored in the `Work.Sasmacr` catalog.

+   1. First, you submit a call to the `Printit` macro, as follows:
+      `%printit`
+   
+   2. The macro processor locates the macro in the SAS catalog `Work.Sasmacr`.
+      Catalog Entry `Work.Sasmacr.Printit.Macro`
+      `%macro printit;
+        %if %systme ne _NULL_ %then %do;
+          proc print data=_last_(obs=5);
+          title "Last Created Data Set is &syslast";
+          run;
+        %end;
+      %mend;`
+   
+   3. The macro processor begins to execute compiled macro language statements from `Printit` (that is, the %IF-%THEN statement). Because the %IF expression is true, the %DO block is processed.
+   
+   4. The macro processor places the text that follows the %DO statement (that is, the PROC PRINT step) on the input stack.
+      Input Stack
+      `proc print data=_last_(obs=5);
+        title "Last Created Data Set is &syslast";
+      run;`
+   
+   5. Word scanning proceeds as usual on the PROC PRINT step. When a macro trigger such as `&syslast` is encountered, the macro reference is passed to the macro processor for resolution. The macro processor returns resolved values to the input stack.
+   
+   6. After the word scanner sends all of the tokens from the PROC PRINT step to the compiler, and the RUN statement is encountered, the PROC PRINT step executes.
+   
+   7. Macro execution pauses while the PROC PRINT step executes, and macro execution stops when the %MEND statement is encountered.

It is possible to conditionally insert individual statements into the input stack, even in the middle of a step.