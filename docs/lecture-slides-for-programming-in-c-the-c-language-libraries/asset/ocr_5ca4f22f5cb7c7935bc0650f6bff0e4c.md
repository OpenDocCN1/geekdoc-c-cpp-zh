# # The Preprocessor

+   prior to compilation, source code transformed by preprocessor

+   preprocessor output then passed to compiler for compilation

+   preprocessor behavior can be controlled by preprocessor directives

+   preprocessor directive occupies single line and consists of:
+   1. hash character (i.e., "#")
+   2. preprocessor instruction (i.e., define, undef, include, if, ifdef, ifndef, else, elif, endif, line, error, and pragma)
+   3. arguments (depending on instruction)
+   4. line break

+   preprocessor can be used to:
+   - conditionally compile parts of source file
+   - define macros and perform macro expansion
+   - include other files
+   - force error to be generated