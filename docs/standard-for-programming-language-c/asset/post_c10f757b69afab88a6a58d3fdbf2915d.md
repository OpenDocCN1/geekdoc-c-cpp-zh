
## Working Draft, Standard for Programming Language C++

Note: this is an early draft. It's known to be incomplete and incorrect, and it has lots of bad formatting.

## Contents

- Contents ii
- List of Tables x
- List of Figures xiv

- 1 General 1
- 1.1 Scope 1
- 1.2 Normative references 1
- 1.3 Terms and definitions 1
- 1.4 Implementation compliance 4
- 1.5 Structure of this International Standard 5
- 1.6 Syntax notation 6
- 1.7 The C++ memory model 6
- 1.8 The C++ object model 7
- 1.9 Program execution 9
- 1.10 Multi-threaded executions and data races 13
- 1.11 Acknowledgments 18

- 2 Lexical conventions 19
- 2.1 Separate translation 19
- 2.2 Phases of translation 19
- 2.3 Character sets 20
- 2.4 Preprocessing tokens 21
- 2.5 Alternative tokens 22
- 2.6 Tokens 22
- 2.7 Comments 23
- 2.8 Header names 23
- 2.9 Preprocessing numbers 23
- 2.10 Identifiers 24
- 2.11 Keywords 25
- 2.12 Operators and punctuators 26
- 2.13 Literals 26

- 3 Basic concepts 36
- 3.1 Declarations and definitions 36
- 3.2 One-definition rule 38
- 3.3 Scope 41
- 3.4 Name lookup 47
- 3.5 Program and linkage 60
- 3.6 Start and termination 63
- 3.7 Storage duration 67
- 3.8 Object lifetime 71
- 3.9 Types 74
- 3.10 Lvalues and rvalues 80
- 3.11 Alignment 81

- 4 Standard conversions 83
- 4.1 Lvalue-to-rvalue conversion 84
- 4.2 Array-to-pointer conversion 84
- 4.3 Function-to-pointer conversion 85
- 4.4 Temporary materialization conversion 85
- 4.5 Qualification conversions 85
- 4.6 Integral promotions 86
- 4.7 Floating-point promotion 86
- 4.8 Integral conversions 86
- 4.9 Floating-point conversions 87
- 4.10 Floating-integral conversions 87
- 4.11 Pointer conversions 87
- 4.12 Pointer to member conversions 87
- 4.13 Function pointer conversions 88
- 4.14 Boolean conversions 88
- 4.15 Integer conversion rank 88

- 5 Expressions 90
- 5.1 Primary expressions 93
- 5.2 Postfix expressions 105
- 5.3 Unary expressions 116
- 5.4 Explicit type conversion (cast notation) 125
- 5.5 Pointer-to-member operators 126
- 5.6 Multiplicative operators 127
- 5.7 Additive operators 127
- 5.8 Shift operators 128
- 5.9 Relational operators 129
- 5.10 Equality operators 129
- 5.11 Bitwise AND operator 131
- 5.12 Bitwise exclusive OR operator 131
- 5.13 Bitwise inclusive OR operator 131
- 5.14 Logical AND operator 131
- 5.15 Logical OR operator 131
- 5.16 Conditional operator 132
- 5.17 Throwing an exception 133
- 5.18 Assignment and compound assignment operators 134
- 5.19 Comma operator 135
- 5.20 Constant expressions 135

- 6 Statements 140
- 6.1 Labeled statement 141
- 6.2 Expression statement 141
- 6.3 Compound statement or block 141
- 6.4 Selection statements 141
- 6.5 Iteration statements 143
- 6.6 Jump statements 146
- 6.7 Declaration statement 147
- 6.8 Ambiguity resolution 148

- 7 Declarations 150
- 7.1 Specifiers 152
- 7.2 Enumeration declarations 169
- 7.3 Namespaces 173
- 7.4 The asm declaration 186
- 7.5 Linkage specifications 186
- 7.6 Attributes 189

- 8 Declarators 196
- 8.1 Type names 197
- 8.2 Ambiguity resolution 198
- 8.3 Meaning of declarators 199
- 8.4 Function definitions 211
- 8.5 Decomposition declarations 214
- 8.6 Initializers 215

- 9 Classes 232
- 9.1 Class names 234
- 9.2 Class members 236
- 9.3 Unions 246
- 9.4 Local class declarations 249

- 10 Derived classes 251
- 10.1 Multiple base classes 252
- 10.2 Member name lookup 254
- 10.3 Virtual functions 257
- 10.4 Abstract classes 261

- 11 Member access control 264
- 11.1 Access specifiers 265
- 11.2 Accessibility of base classes and base class members 266
- 11.3 Friends 269
- 11.4 Protected member access 272
- 11.5 Access to virtual functions 273
- 11.6 Multiple access 273
- 11.7 Nested classes 273

- 12 Special member functions 275
- 12.1 Constructors 275
- 12.2 Temporary objects 278
- 12.3 Conversions 280
- 12.4 Destructors 283
- 12.5 Free store 286
- 12.6 Initialization 288
- 12.7 Construction and destruction 295
- 12.8 Copying and moving class objects 298

- 13 Overloading 306
- 13.1 Overloadable declarations 306
- 13.2 Declaration matching 308
- 13.3 Overload resolution 309
- 13.4 Address of overloaded function 330
- 13.5 Overloaded operators 331
