+   3 A preprocessing directive of the form
+   
+   # line digit-sequence new-line
+   
+   causes the implementation to behave as if the following sequence of source lines begins with a source line that has a line number as specified by the digit sequence (interpreted as a decimal integer). If the digit sequence specifies zero or a number greater than 2147483647, the behavior is undefined.

+   4 A preprocessing directive of the form
+   
+   # line digit-sequence "s-char-sequence_opt" new-line
+   
+   sets the presumed line number similarly and changes the presumed name of the source file to be the contents of the character string literal.

+   5 A preprocessing directive of the form
+   
+   # line pp-tokens new-line
+   
+   (that does not match one of the two previous forms) is permitted. The preprocessing tokens after line on the directive are processed just as in normal text (each identifier currently defined as a macro name is replaced by its replacement list of preprocessing tokens). If the directive resulting after all replacements does not match one of the two previous forms, the behavior is undefined; otherwise, the result is processed as appropriate.

# 16.5 Error directive [cpp.error]

+   1 A preprocessing directive of the form
+   
+   # error pp-tokens_opt new-line
+   
+   causes the implementation to produce a diagnostic message that includes the specified sequence of preprocessing tokens, and renders the program ill-formed.

# 16.6 Pragma directive [cpp.pragma]

+   1 A preprocessing directive of the form
+   
+   # pragma pp-tokens_opt new-line
+   
+   causes the implementation to behave in an implementation-defined manner. The behavior might cause translation to fail or cause the translator or the resulting program to behave in a non-conforming manner. Any pragma that is not recognized by the implementation is ignored.

# 16.7 Null directive [cpp.null]

+   1 A preprocessing directive of the form
+   
+   # new-line
+   
+   has no effect.

# 16.8 Predefined macro names [cpp.predefined]

+   1 The following macro names shall be defined by the implementation:
+   
+   __cplusplus
+   
+   The name __cplusplus is defined to the value 201103L when compiling a C++ translation unit. 157)

157) It is intended that future versions of this standard will replace the value of this macro with a greater value. Non-conforming compilers should use a value with at most five decimal digits.

§ 16.8