
## Mastering C++ Programming Language

### A Beginner's Guide

![](img/6312487c8ce3fb913104d4340b9e93e8_0_0.png)

EDITED BY
Sufyan bin Uzayr

## Mastering Computer Science

Series Editor: Sufyan bin Uzayr

**Mastering C++ Programming Language: A Beginner's Guide**
Divya Sachdeva and Natalya Ustukpayeva

**Mastering Git: A Beginner's Guide**
Sumanna Kaul, Shahrar Raz, and Divya Sachdeva

**Mastering Ruby on Rails: A Beginner's Guide**
Mathew Rooney and Madina Karybzhanova

**Mastering Sketch: A Beginner's Guide**
Mathew Rooney and Md Javed Khan

**Mastering C#: A Beginner's Guide**
Mohamed Musthafa MC, Divya Sachdeva, and Reza Nafim

**Mastering GitHub Pages: A Beginner's Guide**
Sumanna Kaul and Shahrar Raz

For more information about this series, please visit: https://www.routledge.com/Mastering-Computer-Science/book-series/MCS

The “Mastering Computer Science” series of books are authored by the Zeba Academy team members, led by Sufyan bin Uzayr.

Zeba Academy is an EdTech venture that develops courses and content for learners primarily in STEM fields, and offers education consulting to Universities and Institutions worldwide. For more info, please visit https://zeba.academy

## Mastering C++ Programming Language

### A Beginner's Guide

Edited by Sufyan bin Uzayr

CRC Press
Taylor & Francis Group
Boca Raton London New York
CRC Press is an imprint of Taylor & Francis Group, an informa business

First edition published 2022
by CRC Press
6000 Broken Sound Parkway NW, Suite 300, Boca Raton, FL 33487-2742

and by CRC Press
2 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN

CRC Press is an imprint of Taylor & Francis Group, LLC

© 2022 Sufyan bin Uzayr

Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, access www.copyright.com or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400. For works that are not available on CCC please contact mpkbookspermissions@tandf.co.uk

Trademark Notice: Product or corporate names may be trademarks or registered trademarks and are used only for identification and explanation without intent to infringe.

ISBN: 978-1-032-10321-1 (hbk)
ISBN: 978-1-032-10320-4 (pbk)
ISBN: 978-1-003-21472-6 (ebk)
DOI: 10.1201/9781003214762

Typeset in Minion
by KnowledgeWorks Global Ltd.

## Contents

- About the Editor, xxi

### CHAPTER 1. Introduction to C++ 1

- WHAT IS C++? 2
- WHICH IS MORE DIFFICULT TO LEARN: C OR C++? 4
- C++ Compilers Are Accessible Which You Can Use to Incorporate and Run 4
- USES OF C++ PROGRAMMING 4
- FEATURES OF C++ 6
- OBJECT-ORIENTED PROGRAMMING LANGUAGE 6
- ELEMENTS OF C++ 7
- Stage Dependent 8
- Mid-Level Programming Language 8
- Organized Programming Language 8
- Rich Library 8
- Memory Management 9
- Incredible and Fast 9
- Pointers 10
- Compiler-Based Language 10
- Syntax-Based Language 10

### ALL YOU REQUIRED TO KNOW ABOUT OBJECT-ORIENTED PROGRAMMING IN C++

- What Is Object-Oriented Programming? 10
- Object-Oriented Programming 11
- Objects 12
- Classes 12
- Encapsulation 13
- Abstraction 13
- Polymorphism 14
- Inheritance 15

### C++ INSTALLATION

- Create and Execute a C++ Console Application Project 16
- Prerequisites 16

### CHAPTER 2. Getting Started With C++ 17

- COMPILE AND EXECUTE C++ PROGRAM 18
- SEMICOLONS AND BLOCKS 19
- Identifiers 20
- Keywords 20
- COMMENTS 21
- DATA TYPES 21
- Primitive Built-In Types 21
- VARIABLE TYPES 23
- VARIABLE DECLARATION 24
- Lvalues and Rvalues Are Two Distinct Sorts of Qualities 26
- Local Variables 26
- Global Level Variables 27
- Initializing Local and Global Variables 28
- CONSTANTS 28
- Boolean Literals 30
- Literals of Characters 30
- Literals in a String 31
- MODIFIER 31
- Qualifiers Types 32
- STORAGE CLASSES 33
- OPERATORS 35
- Arithmetic Operators 35
- Relational Operators 36
- Logical Operators 36
- Bitwise Operators 37
- Assignment Operators 37
- Misc Operators 38
- OPERATORS PRECEDENCE 38
- LOOP IN C++ 39
- Control Statements for Loops 40
- Infinite Loop 40
- DECISION-MAKING STATEMENTS 41
- CONDITIONAL OPERATOR? 41
- FUNCTIONS IN C++ 42
- Declarations of Functions 44
- Making a Function Call 44
- Arguments for Functions 44
- Parameters Default Values 45
- NUMBERS IN C++ 47
- Numbers Defining 47
- Math Operations 47
- ARRAYS 48
- STRINGS 49
- Character String 49
- String Class 51
- POINTERS 52
- DATE AND TIME 53
- BASIC INPUT/OUTPUT 54
- DATA STRUCTURES 55
- Data Structures of Various Types 56
- Data Structures Operations 57
- OBJECT ORIENTED 57
- Classes and Objects in C++ 57
- Class Definitions in C++ 57
- C++ Objects 58
- Members Having Access to Data 59
- Detail on Classes and Objects 60
- Inheritance 61
- Base and Derived Classes 61
- Inheritance and Access Control 63
- Types 64
- Multiple Inheritance 65
- OVERLOADING 67
- Overloading Function 67
- Overloading Operators 69
- Polymorphism 72
- Data Abstraction 74
- Data Abstraction's Advantages 76
- Encapsulation 78
- Interfaces 81
- HOW TO WORK WITH FILE TAKING CARE OF IN C++? 84
- Document Handling in C++ 84
- File Handling in C++ 88
- THE MOST EFFECTIVE METHOD TO IMPLEMENT DATA ABSTRACTION IN C++ 93
- Abstraction in C++ 93
- Kinds of Abstraction 94
- Benefits of Abstraction 94
- HOW TO IMPLEMENT COPY CONSTRUCTOR IN C++? 95
- DATA HIDING 97
- Encapsulation 98
- Abstraction 99
- Data Hiding 100
- IN C++, HOW DO YOU IMPLEMENT CONSTRUCTORS AND DESTRUCTORS? 102
- Constructors and Destructors in C++ 103
- Constructor 103
- Default Constructor 103
- Parameterized Constructor 104
- Copy Constructor 106
- Destructor 107
- Virtual Destructor 108
- BASIC INPUT/OUTPUT IN C++ 109
- Header Files for the I/O Library 109
- (cout) The Standard Output Stream 110
- (cin) The Standard Input Stream 111
- (cerr) The Standard Error Stream 112
- (clog) The Standard Log Stream 112
- C++ DATA STRUCTURES 113
- Structure Defining 114
- Using the Member to Access Structure Members 115
- Structures as Function Arguments 117

### CHAPTER 3. Working With Numbers and Spaces 121

- CHANGING NUMERIC TYPES TO STRING TYPES 122
- Changing a String to a Number 122
- Changing a Number to a String 124
- The First Method Is to Use String Streams 124
- The Second Method Is Used to String Function () 125
- The Third Method Is Used to Boost Lexical Cast 127
- Variable Types and Limitations Are Standard 128
- C++ NUMERIC DATA TYPES 130
- Types of Primitive Data 130
- Derived Data Types 131
- User-Defined Data Types 131
- C++ Provides the Following Primitive Data Types 131
- User-Defined Literals' Objectives 132
- Integers 133
- Decimal 134
- Floating Points 134
- LITERALS SPECIFIED BY THE USER 135
- COOKED 136
- Literals Specified by the User 136
- Cooked Literals 136
