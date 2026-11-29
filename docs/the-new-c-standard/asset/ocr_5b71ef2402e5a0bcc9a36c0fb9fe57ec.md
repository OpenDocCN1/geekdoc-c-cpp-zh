+   - providing a default label even when it can be shown that all possible switch values are covered by labels
+   - guideline recommendations that require a return at the end of a function, even though flow analysis shows it is never reached

+   - Conditional compilation based on translation-time constants in the conditional expressions of **if** statements, instead of using **#if/#endif**.
+   - Coding error.
+   - Using symbolic representations. For instance, a symbolic name, representing a numeric value, appearing as an operand, or the typedef name used in a cast operation that happens to denote the same C type as operand.
+   - Design oversight:
+     - an **if** statement that can never be true, or is always false, based on characteristics of the application
+   - Cut-and-paste of existing code rather than creating a new function.
+   - Specification changes:
+     - conditions that could previously have been true become impossible to satisfy
+   - At the highest level, code may only be executed when certain hardware is available (e.g., joystick).
+   - A developer is aware of the situation but does not consider it worth investing effort to remove the code.

Locating all dead code within a program is technically a very difficult problem. The most commonly seen levels of analysis operate at the function and statement level. Automatic tools provide a partial solution to dealing with the complexities of detecting dead code. Such tools can operate at differing levels of sophistication:

+   - analyze each expression in isolation:
+     - detects expressions that do not contain any side effects
+   - simple flow analysis within a function:
+     - detects redundant statements
+   - symbolic flow analysis within a function, called intraprocedural analysis:
+     - detects **if/while/for** never/always executed
+   - flow analysis, including information across function calls, called interprocedural analysis:
+     - the additional information allows a more thorough job to be done
+   - complete program analysis:
+     - Many linkers do not include function definitions that are never referenced in the program image. The extent to which objects that are not references are included in a program image varies.

K2.2 symbolic range expression syntax

140 linkers program image