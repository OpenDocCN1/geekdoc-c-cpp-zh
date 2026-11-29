# Introduction

0 With the introduction of new devices and extended character sets, new features may be added to this International Standard. Subclauses in the language and library clauses warn implementors and programmers of usages of which, though valid in themselves, may conflict with future additions.

Certain features are obsolete, which means that they may be considered for withdrawal in future revisions of this International Standard. They are retained because of their widespread use, but their use in new implementations (for implementation features) or new programs (for language [6.11] or library features [7.26]) is discouraged.

This International Standard is divided into four major subdivisions:

+   - preliminary elements (clauses 1–4);
+   - the characteristics of environments that translate and execute C programs (clause 5);
+   - the language syntax, constraints, and semantics (clause 6);
+   - the library facilities (clause 7).

Examples are provided to illustrate possible forms of the constructions described. Footnotes are provided to emphasize consequences of the rules described in that subclause or elsewhere in this International Standard. References are used to refer to other related subclauses. Recommendations are provided to give advice or guidance to implementors. Annexes provide additional information and summarize the information contained in this International Standard. A bibliography lists documents that were referred to during the preparation of the standard.

The language clause (clause 6) is derived from “The C Reference Manual”.

The library clause (clause 7) is based on the 1984 /usr/group Standard.

+   1. Effort invested in producing the C Standard ... 19
+   2. Updates to C90 ... 21
+   3. Introduction ... 24
+   4. Translation environment ... 26
+      4.1. Developer expectations ... 26
+      4.2. The language specification ... 27
+      4.3. Implementation products ... 27
+      4.4. Translation technology ... 28
+         4.4.1. Translator optimizations ... 30
+   5. Execution environment ... 32
+      5.1. Host processor characteristics ... 33
+         5.1.1. Overcoming performance bottlenecks ... 36
+      5.2. Runtime library ... 39
+   6. Measuring implementations ... 39
+      6.1. SPEC benchmarks ... 39
+      6.2. Other benchmarks ... 40
+      6.3. Processor measurements ... 41
+   7. Introduction ... 41
+   8. Source code cost drivers ... 42
+      8.1. Guideline cost/benefit ... 43
+         8.1.1. What is the cost? ... 43
+         8.1.2. What is the benefit? ... 43
+         8.1.3. Safer software? ... 44
+      8.2. Code development's place in the universe ... 44
+      8.3. Staffing ... 45
+         8.3.1. Training new staff ... 46
+      8.4. Return on investment ... 46
+         8.4.1. Some economics background ... 47
+            8.4.1.1. Discounting for time ... 47
+            8.4.1.2. Taking risk into account ... 48
+            8.4.1.3. Net Present Value ... 48