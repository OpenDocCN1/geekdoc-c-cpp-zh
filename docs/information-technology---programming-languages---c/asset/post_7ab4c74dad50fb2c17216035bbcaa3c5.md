
## Information technology — Programming languages — C++

Technologies de l'information — Langages de programmation — C++

![](img/a3343ecd5e6f168b6932816f4f3e5709_1_0.png)

## COPYRIGHT PROTECTED DOCUMENT

© ISO/IEC 2011 Unless otherwise specified, no part of this publication may be reproduced or utilized in any form or by any means, electronic or mechanical, including photocopying and microfilm, without permission in writing from either ISO at the address below or ISO's member body in the country of the requester.

ISO copyright office
Case postale 56 • CH-1211 Geneva 20
Tel. + 41 22 749 01 11
Fax + 41 22 749 09 47
E-mail: copyright@iso.org
Web: www.iso.org

Published in Switzerland

## Contents

- Contents .................................................... iii
- List of Tables ............................................ xi
- List of Figures ........................................... xv

- 1 General ................................................. 1
- 1.1 Scope ................................................. 1
- 1.2 Normative references ................................ 1
- 1.3 Terms and definitions ............................... 2
- 1.4 Implementation compliance ........................... 5
- 1.5 Structure of this International Standard ............ 6
- 1.6 Syntax notation ....................................... 6
- 1.7 The C++ memory model ................................ 7
- 1.8 The C++ object model ................................ 7
- 1.9 Program execution ................................... 8
- 1.10 Multi-threaded executions and data races ........... 12
- 1.11 Acknowledgments .................................... 16

- 2 Lexical conventions ................................... 17
- 2.1 Separate translation ................................ 17
- 2.2 Phases of translation ............................... 17
- 2.3 Character sets ...................................... 18
- 2.4 Trigraph sequences .................................. 19
- 2.5 Preprocessing tokens ................................ 20
- 2.6 Alternative tokens .................................. 21
- 2.7 Tokens .............................................. 21
- 2.8 Comments ............................................ 21
- 2.9 Header names ........................................ 22
- 2.10 Preprocessing numbers .............................. 22
- 2.11 Identifiers ........................................ 22
- 2.12 Keywords ........................................... 23
- 2.13 Operators and punctuators .......................... 24
- 2.14 Literals ........................................... 24

- 3 Basic concepts ........................................ 34
- 3.1 Declarations and definitions ........................ 34
- 3.2 One definition rule ................................. 36
- 3.3 Scope ............................................... 38
- 3.4 Name lookup ......................................... 45
- 3.5 Program and linkage ................................. 59
- 3.6 Start and termination ............................... 62
- 3.7 Storage duration .................................... 65
- 3.8 Object lifetime ..................................... 69
- 3.9 Types ............................................... 72
- 3.10 Lvalues and rvalues ................................ 78
- 3.11 Alignment . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 80

## 4 Standard conversions . . . . . . . . . . . . . . . . . . . . . . . . . 81

- 4.1 Lvalue-to-rvalue conversion . . . . . . . . . . . . . . . . . . . . 82
- 4.2 Array-to-pointer conversion . . . . . . . . . . . . . . . . . . . . 82
- 4.3 Function-to-pointer conversion . . . . . . . . . . . . . . . . . . 82
- 4.4 Qualification conversions . . . . . . . . . . . . . . . . . . . . . 82
- 4.5 Integral promotions . . . . . . . . . . . . . . . . . . . . . . . . 83
- 4.6 Floating point promotion . . . . . . . . . . . . . . . . . . . . . 84
- 4.7 Integral conversions . . . . . . . . . . . . . . . . . . . . . . . . 84
- 4.8 Floating point conversions . . . . . . . . . . . . . . . . . . . . 84
- 4.9 Floating-integral conversions . . . . . . . . . . . . . . . . . . . 85
- 4.10 Pointer conversions . . . . . . . . . . . . . . . . . . . . . . . . 85
- 4.11 Pointer to member conversions . . . . . . . . . . . . . . . . . . 85
- 4.12 Boolean conversions . . . . . . . . . . . . . . . . . . . . . . . 86
- 4.13 Integer conversion rank . . . . . . . . . . . . . . . . . . . . . 86

## 5 Expressions . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 87

- 5.1 Primary expressions . . . . . . . . . . . . . . . . . . . . . . . . 89
- 5.2 Postfix expressions . . . . . . . . . . . . . . . . . . . . . . . . 97
- 5.3 Unary expressions . . . . . . . . . . . . . . . . . . . . . . . . . 109
- 5.4 Explicit type conversion (cast notation) . . . . . . . . . . . . . 117
- 5.5 Pointer-to-member operators . . . . . . . . . . . . . . . . . . . 118
- 5.6 Multiplicative operators . . . . . . . . . . . . . . . . . . . . . 119
- 5.7 Additive operators . . . . . . . . . . . . . . . . . . . . . . . . 119
- 5.8 Shift operators . . . . . . . . . . . . . . . . . . . . . . . . . . 121
- 5.9 Relational operators . . . . . . . . . . . . . . . . . . . . . . . 121
- 5.10 Equality operators . . . . . . . . . . . . . . . . . . . . . . . . 122
- 5.11 Bitwise AND operator . . . . . . . . . . . . . . . . . . . . . . 123
- 5.12 Bitwise exclusive OR operator . . . . . . . . . . . . . . . . . . 123
- 5.13 Bitwise inclusive OR operator . . . . . . . . . . . . . . . . . . 123
- 5.14 Logical AND operator . . . . . . . . . . . . . . . . . . . . . . 123
- 5.15 Logical OR operator . . . . . . . . . . . . . . . . . . . . . . . 124
- 5.16 Conditional operator . . . . . . . . . . . . . . . . . . . . . . . 124
- 5.17 Assignment and compound assignment operators . . . . . . . . . 125
- 5.18 Comma operator . . . . . . . . . . . . . . . . . . . . . . . . . 127
- 5.19 Constant expressions . . . . . . . . . . . . . . . . . . . . . . 127

## 6 Statements . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 130

- 6.1 Labeled statement . . . . . . . . . . . . . . . . . . . . . . . . . 130
- 6.2 Expression statement . . . . . . . . . . . . . . . . . . . . . . . 130
- 6.3 Compound statement or block . . . . . . . . . . . . . . . . . . . 130
- 6.4 Selection statements . . . . . . . . . . . . . . . . . . . . . . . 131
- 6.5 Iteration statements . . . . . . . . . . . . . . . . . . . . . . . 133
- 6.6 Jump statements . . . . . . . . . . . . . . . . . . . . . . . . . 136
- 6.7 Declaration statement . . . . . . . . . . . . . . . . . . . . . . 137
- 6.8 Ambiguity resolution . . . . . . . . . . . . . . . . . . . . . . . 138

## 7 Declarations . . . . . . . . . . . . . . . . . . . . . . . . . . . . 140

- 7.1 Specifiers . . . . . . . . . . . . . . . . . . . . . . . . . . . . 142
- 7.2 Enumeration declarations . . . . . . . . . . . . . . . . . . . . . 157
- 7.3 Namespaces .................................................................... 161
- 7.4 The asm declaration ........................................................ 173
- 7.5 Linkage specifications ...................................................... 174
- 7.6 Attributes ........................................................................ 177

## 8 Declarators ........................................................................ 182

- 8.1 Type names ...................................................................... 183
- 8.2 Ambiguity resolution ........................................................ 184
- 8.3 Meaning of declarators ...................................................... 186
- 8.4 Function definitions ........................................................ 198
- 8.5 Initializers ...................................................................... 202

## 9 Classes .............................................................................. 216

- 9.1 Class names ...................................................................... 218
- 9.2 Class members .................................................................. 220
- 9.3 Member functions .............................................................. 222
- 9.4 Static members .................................................................. 225
- 9.5 Unions .............................................................................. 227
- 9.6 Bit-fields .......................................................................... 229
- 9.7 Nested class declarations .................................................... 229
- 9.8 Local class declarations ...................................................... 231
- 9.9 Nested type names .............................................................. 231

## 10 Derived classes .................................................................... 233

- 10.1 Multiple base classes ........................................................ 234
- 10.2 Member name lookup ........................................................... 236
- 10.3 Virtual functions .............................................................. 240
- 10.4 Abstract classes ............................................................... 244

## 11 Member access control .......................................................... 246

- 11.1 Access specifiers .............................................................. 248
- 11.2 Accessibility of base classes and base class members ............... 249
- 11.3 Friends ............................................................................ 251
- 11.4 Protected member access ...................................................... 254
- 11.5 Access to virtual functions .................................................. 255
- 11.6 Multiple access .................................................................. 256
- 11.7 Nested classes .................................................................. 256

## 12 Special member functions ....................................................... 257

- 12.1 Constructors ...................................................................... 257
- 12.2 Temporary objects .............................................................. 260
- 12.3 Conversions ........................................................................ 262
- 12.4 Destructors ........................................................................ 265
- 12.5 Free store .......................................................................... 267
- 12.6 Initialization ...................................................................... 269
- 12.7 Construction and destruction ................................................. 275
- 12.8 Copying and moving class objects ........................................... 278
- 12.9 Inheriting constructors ........................................................ 286

## 13 Overloading .......................................................................... 289

- 13.1 Overloadable declarations ...................................................... 289
