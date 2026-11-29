A namespace alias (§14.4.2) cannot be used to re-open a namespace.

# Section 14.3

# Modularization and Interfaces

# 14.3 Modularization and Interfaces

Any realistic program consists of a number of separate parts. For example, even the simple “Hello, world!” program involves at least two parts: the user code requests Hello, world! to be printed, and the I/O system does the printing.

Consider the desk calculator example from §10.2. It can be viewed as composed of five parts:

+   [1] The parser, doing syntax analysis: expr(), term(), and prim()
+   
+   [2] The lexer, composing tokens out of characters: Kind, Token, Token_stream, and ts
+   
+   [3] The symbol table, holding (string,value) pairs: table
+   
+   [4] The driver: main() and calculate()
+   
+   [5] The error handler: error() and number_of_errors