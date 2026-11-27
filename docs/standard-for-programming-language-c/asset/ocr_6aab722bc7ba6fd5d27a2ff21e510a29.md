# Contents

+   Contents . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . ii
+   List of Tables . . . . . . . . . . . . . . . . . . . . . . . . . . . x
+   List of Figures . . . . . . . . . . . . . . . . . . . . . . . . . . xiv

+   1 General . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1
+   1.1 Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1
+   1.2 Normative references . . . . . . . . . . . . . . . . . . . . . . 1
+   1.3 Terms and definitions . . . . . . . . . . . . . . . . . . . . . 1
+   1.4 Implementation compliance . . . . . . . . . . . . . . . . . . . 4
+   1.5 Structure of this International Standard . . . . . . . . . . . . 5
+   1.6 Syntax notation . . . . . . . . . . . . . . . . . . . . . . . . 6
+   1.7 The C++ memory model . . . . . . . . . . . . . . . . . . . . . 6
+   1.8 The C++ object model . . . . . . . . . . . . . . . . . . . . . 7
+   1.9 Program execution . . . . . . . . . . . . . . . . . . . . . . . 9
+   1.10 Multi-threaded executions and data races . . . . . . . . . . . 13
+   1.11 Acknowledgments . . . . . . . . . . . . . . . . . . . . . . . 18

+   2 Lexical conventions . . . . . . . . . . . . . . . . . . . . . . . 19
+   2.1 Separate translation . . . . . . . . . . . . . . . . . . . . . 19
+   2.2 Phases of translation . . . . . . . . . . . . . . . . . . . . . 19
+   2.3 Character sets . . . . . . . . . . . . . . . . . . . . . . . . 20
+   2.4 Preprocessing tokens . . . . . . . . . . . . . . . . . . . . . 21
+   2.5 Alternative tokens . . . . . . . . . . . . . . . . . . . . . . 22
+   2.6 Tokens . . . . . . . . . . . . . . . . . . . . . . . . . . . . 22
+   2.7 Comments . . . . . . . . . . . . . . . . . . . . . . . . . . . 23
+   2.8 Header names . . . . . . . . . . . . . . . . . . . . . . . . . 23
+   2.9 Preprocessing numbers . . . . . . . . . . . . . . . . . . . . . 23
+   2.10 Identifiers . . . . . . . . . . . . . . . . . . . . . . . . . 24
+   2.11 Keywords . . . . . . . . . . . . . . . . . . . . . . . . . . . 25
+   2.12 Operators and punctuators . . . . . . . . . . . . . . . . . . 26
+   2.13 Literals . . . . . . . . . . . . . . . . . . . . . . . . . . . 26

+   3 Basic concepts . . . . . . . . . . . . . . . . . . . . . . . . . . 36
+   3.1 Declarations and definitions . . . . . . . . . . . . . . . . . 36
+   3.2 One-definition rule . . . . . . . . . . . . . . . . . . . . . . 38
+   3.3 Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 41
+   3.4 Name lookup . . . . . . . . . . . . . . . . . . . . . . . . . . 47
+   3.5 Program and linkage . . . . . . . . . . . . . . . . . . . . . . 60
+   3.6 Start and termination . . . . . . . . . . . . . . . . . . . . . 63
+   3.7 Storage duration . . . . . . . . . . . . . . . . . . . . . . . . 67
+   3.8 Object lifetime . . . . . . . . . . . . . . . . . . . . . . . . 71
+   3.9 Types . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 74
+   3.10 Lvalues and rvalues . . . . . . . . . . . . . . . . . . . . . . 80
+   3.11 Alignment . . . . . . . . . . . . . . . . . . . . . . . . . . . 81