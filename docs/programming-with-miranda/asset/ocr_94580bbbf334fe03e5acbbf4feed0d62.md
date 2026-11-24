+   1. The file types.m exports definitions for common types and exports definitions for the functions equal and notequal.
+   2. The file sublist.m exports a definition for the function sublist but keeps the function startswith private.
+   3. The file stdlex.m exports a definition for the function lex but keeps many other functions private.
+   4. The file grep.m exports the function xgrep, which relies on the definitions of sublist and lex.
+   5. The file main.m is used to combine all the other files, to create the function grep.

![](bbox=[0.15, 0.32, 0.85, 0.68])

Figure 9.3 A large program divided into five files.

# 9.4.2 Incorporating “End of Line” and “Start of Line”

As shown in Section 3.9.2, the regular expression can be expressed as a list of pairs; the first component representing the type of match (zero or more, or one