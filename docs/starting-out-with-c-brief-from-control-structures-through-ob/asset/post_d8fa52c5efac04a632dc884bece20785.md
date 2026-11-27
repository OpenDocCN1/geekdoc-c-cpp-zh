
## BRIEF VERSION
## STARTING OUT WITH
## C++
From Control Structures through Objects
sixth edition
## TONY GADDIS

## C++ Quick Reference

| Data Type | Description |
| :--- | :--- |
| char | Character |
| unsigned char | Unsigned Character |
| int | Integer |
| short int | Short integer |
| short | Same as short int |
| unsigned short int | Unsigned short integer |
| unsigned short | Same as unsigned short int |
| unsigned int | Unsigned integer |
| unsigned | Same as unsigned int |
| long int | Long integer |
| long | Same as long int |
| unsigned long int | Unsigned long int |
| unsigned long | Same as unsigned long int |
| float | Single precision floating point |
| double | Double precision floating point |
| long double | Long double precision floating point |

### Commonly Used Operators

### Assignment Operators
- = Assignment
- += Combined addition/assignment
- -= Combined subtraction/assignment
- *= Combined multiplication/assignment
- /= Combined division/assignment
- %= Combined modulus/assignment

### Arithmetic Operators
- + Addition
- - Subtraction
- * Multiplication
- / Division
- % Modulus (remainder)

### Relational Operators
- < Less than
- <= Less than or equal to
- > Greater than
- >= Greater than or equal to
- == Equal to
- != Not equal to

### Logical Operators
- && AND
- || OR
- ! NOT

### Increment/Decrement
- ++ Increment
- -- Decrement

### Forms of the if Statement

### Simple if
Form: `if (expression) statement;`
Example: `if (x < y) x++;`

### if/else
Form:
`if (expression) statement;`
`else statement;`
Example:
`if (x < y) x++;`
`else x--;`

### if/else if
Form:
`if (expression) statement;`
`else if (expression) statement;`
`else statement;`
Example:
`if (x < y) x++;`
`else if (x < z) x--;`
`else y++;`

### To conditionally-execute more than one statement, enclose the statements in braces
Form:
`if (expression) { statement; statement; }`
Example:
`if (x < y) { x++; cout << x; }`

### Conditional Operator ?:

### Form
`expression ? expression : expression`

### Example
`x = a < b ? a : b;`

The statement above works like:
`if (a < b) x = a;`
`else x = b;`

### The while Loop

### Form
`while (expression) statement;`

### Example
`while (x < 100) cout << x++ << endl;`
`while (x < 100) { cout << x << endl; x++; }`

### The do-while Loop

### Form
`do statement; while (expression);`

### Example
`do cout << x++ << endl; while (x < 100);`
`do { cout << x << endl; x++; } while (x < 100);`

### Web Sites
For the Starting Out with C++ Series aw.com/gaddisbooks
For Addison-Wesley Computing aw.com/computing

| Chapter | Details |
|---|---|
| **Chapter 1** | Introduction to Flowcharting, p. 19<br>Designing a Program with Pseudocode, p. 19<br>Designing the Account Balance Program, p. 25<br>Predicting the Result of Problem 33, p. 25 |
| **Chapter 2** | Using cout, p. 31<br>Variable Definitions, p. 37<br>Assignment Statements and Simple Math Expressions, p. 59<br>Solving the Restaurant Bill problem, p. 75 |
| **Chapter 3** | Reading Input with cin, p. 79<br>Formatting Numbers with setprecision, p. 115<br>Writing Data to a File, p. 140<br>Reading Data from a File, p. 141<br>Solving the Stadium Seating Problem, p. 152 |
| **Chapter 4** | The if Statement, p. 164<br>The if/else Statement, p. 177<br>The if/else if Statement, p. 187<br>Solving the Time Calculator Problem, p. 235 |
| **Chapter 5** | The while Loop, p. 246<br>The for Loop, p. 262<br>Solving the Calories Burned Problem, p. 291 |
| **Chapter 6** | Functions and Arguments, p. 309<br>Value-Returning Functions, p. 322<br>Solving the Markup Problem, p. 365 |
| **Chapter 7** | Accessing Array Elements with a Loop, p. 378<br>Passing an Array to a Function, p. 401<br>Solving the Chips and Salsa Problem, p. 443 |
| **Chapter 8** | The Binary Search, p. 454<br>The Selection Sort, p. 469<br>Solving the Charge Account Validation Modification Problem, p. 487 |
| **Chapter 9** | Dynamically Allocating an Array, p. 519<br>Solving the getString Function Problem, p. 538 |
| **Chapter 10** | Writing a C-String-Handling Function, p. 564<br>Using the string Class, p. 570<br>Solving the Backward String Problem, p. 584 |

## LOCATION OF VIDEONOTES IN THE TEXT (continued)

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_3_0.png)

| Chapter | Details |
| :--- | :--- |
| Chapter 11 | Creating a Structure, p. 591<br>Passing a Structure to a Function, p. 610<br>Solving the Weather Statistics Problem, p. 644 |
| Chapter 12 | Passing File Stream Objects to Functions, p. 661<br>Working with Multiple Files, p. 673<br>Solving the File Encryption Filter Problem, p. 703 |
| Chapter 13 | Writing a Class, p. 712<br>Defining an Instance of a Class, p. 717<br>Solving the Employee Class Problem, p. 792 |
| Chapter 14 | Operator Overloading, p. 819<br>Class Aggregation, p. 848<br>Solving the NumDays Problem, p. 864 |
| Chapter 15 | Redefining a Base Class Function in a Derived Class, p. 893<br>Polymorphism, p. 903<br>Solving the Employee and ProductionWorker Classes Problem, p. 936 |

## STARTING OUT WITH
## C++
## From Control Structures through Objects
## 6th Edition Brief Version
Tony Gaddis

![](img/8a6f7d0a364160fcfe3be8e8f9c9c10b_4_0.png)

- Editor-in-Chief: Michael Hirsch
- Editorial Assistant: Stephanie Sellinger
- Managing Editor: Jeffry Holcomb
- Senior Production Supervisor: Marilyn Lloyd
- Marketing Manager: Erin Davis
- Marketing Coordinator: Kathryn Ferranti
- Senior Media Buyer: Julie Richland
- Media Assistant: Katelyn Boller
- Senior Manufacturing Buyer: Carol Melville
- Project Coordination: Sherrill Redd/Apartra, Inc.
- Production Services: Apartra®, Inc.
- Art Director, Cover: Linda Knowles
- Cover Designer: Joyce Costentino Wells/JWells Design
- Cover Image: Getty Images/Photographer: David Muir

Access the latest information about Addison-Wesley Computer Science titles from our World Wide Web site: http://www.pearsonhighered.com/cs

Many of the designations used by manufacturers and sellers to distinguish their products are claimed as trademarks. Where those designations appear in this book, and Addison-Wesley was aware of a trademark claim, the designations have been printed in initial caps or all caps.

The programs and applications presented in this book have been included for their instructional value. They have been tested with care but are not guaranteed for any particular purpose. The publisher does not offer any warranty or representation, nor does it accept any liabilities with respect to the programs or applications.

The interior of this book was composed in Aptara, Inc. The basal text font is set in Sabon 10/12.5; the chapter titles, headings, running heads, and folios are all set in Stone Sans; the programming code is set in Courier10 Pitch BT 9/11.

## Library of Congress Cataloging-in-Publication Data

Copyright © 2010 Pearson Education, Inc.

All rights reserved. No part of this publication may be reproduced, stored in a retrieval system, or transmitted, in any form or by any means, electronic, mechanical, photocopying, recording, or otherwise, without the prior written permission of the publisher. Printed in the United States of America.

For information on obtaining permission for use of material in this work, please submit a written request to Pearson Education, Inc., Rights and Contracts Department, 501 Boylston Street, Suite 900, Boston, MA 02116, fax your request to 617-671-3447, or e-mail at http://www.pearsoned.com/legal/permissions.htm.

## Contents at a Glance

- Preface xiii
- CHAPTER 1 Introduction to Computers and Programming 1
- CHAPTER 2 Introduction to C++ 27
- CHAPTER 3 Expressions and Interactivity 79
- CHAPTER 4 Making Decisions 159
- CHAPTER 5 Looping 241
- CHAPTER 6 Functions 297
- CHAPTER 7 Arrays 373
- CHAPTER 8 Searching and Sorting Arrays 451
- CHAPTER 9 Pointers 491
- CHAPTER 10 Characters, Strings, and the string Class 541
- CHAPTER 11 Structured Data 589
- CHAPTER 12 Advanced File Operations 651
- CHAPTER 13 Introduction to Classes 705
- CHAPTER 14 More About Classes 801
- CHAPTER 15 Inheritance, Polymorphism, and Virtual Functions 871
- Appendix A: The ASCII Character Set 945
- Appendix B: Operator Precedence and Associativity 949
- Index 951

- Student CD The following appendices are on the accompanying Student CD.
- Appendix C: Introduction to Flowcharting
- Appendix D: Using UML in Class Design
- Appendix E: Namespaces
- Appendix F: Writing Managed C++ Code for the .NET Framework
- Appendix G: Passing Command Line Arguments
- Appendix H: Header File and Library Function Reference
