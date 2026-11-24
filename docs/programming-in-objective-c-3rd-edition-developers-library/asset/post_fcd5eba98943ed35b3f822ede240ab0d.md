
## Programming in Objective-C 2.0

Third Edition

Stephen G. Kochan

A complete introduction to the Objective-C language for Mac OS X and iPhone development

## Developer's Library

![](img/5fde706c2403471710635b881cbb8ab4_0_0.png)

## Programming in Objective-C

Third Edition

## Developer's Library

### ESSENTIAL REFERENCES FOR PROGRAMMING PROFESSIONALS

Developer's Library books are designed to provide practicing programmers with unique, high-quality references and tutorials on the programming languages and technologies they use in their daily work.

All books in the Developer's Library are written by expert technology practitioners who are especially skilled at organizing and presenting information in a way that's useful for other programmers.

Key titles include some of the best, most widely acclaimed books within their topic areas:

- **PHP & MySQL Web Development**
  Luke Welling & Laura Thomson
  ISBN 978-0-672-32916-6

- **MySQL**
  Paul DuBois
  ISBN-13: 978-0-672-32938-8

- **Linux Kernel Development**
  Robert Love
  ISBN-13: 978-0-672-32946-3

- **Python Essential Reference**
  David Beazley
  ISBN-13: 978-0-672-32978-4

- **PostgreSQL**
  Korry Douglas
  ISBN-13: 978-0-672-32756-2

- **C++ Primer Plus**
  Stephen Prata
  ISBN-13: 978-0-321-77640-2

Developer's Library books are available in print and in electronic formats at most retail and online bookstores, as well as by subscription from Safari Books Online at safari.informit.com

## Programming in Objective-C

## Third Edition

Stephen G. Kochan

Addison-Wesley

Upper Saddle River, NJ · Boston · Indianapolis · San Francisco
New York · Toronto · Montreal · London · Munich · Paris · Madrid
Cape Town · Sydney · Tokyo · Singapore · Mexico City

## Programming in Objective-C, Third Edition
Copyright © 2011 by Pearson Education, Inc.

All rights reserved. No part of this book shall be reproduced, stored in a retrieval system, or transmitted by any means, electronic, mechanical, photocopying, recording, or otherwise, without written permission from the publisher. No patent liability is assumed with respect to the use of the information contained herein. Although every precaution has been taken in the preparation of this book, the publisher and author assume no responsibility for errors or omissions. Nor is any liability assumed for damages resulting from the use of the information contained herein.

ISBN-13: 978-0-321-71139-7
ISBN-10: 0-321-71139-4

Library of Congress Cataloging-in-Publication Data:
Kochan, Stephen G.
Programming in Objective-C / Stephen G. Kochan. – 3rd ed.
p. cm.
Includes index.
ISBN 978-0-321-71139-7 (pbk.)
1. Objective-C (Computer program language) 2. Object-oriented programming. (Computer science) 3. Macintosh (Computer)-Programming.
I. Title.
QA76.64.K655 2011
005.117-dc23
2011015714

Printed in the United States of America
First Printing, June 2011

Trademarks
All terms mentioned in this book that are known to be trademarks or service marks have been appropriately capitalized. Pearson cannot attest to the accuracy of this information. Use of a term in this book should not be regarded as affecting the validity of any trademark or service mark.

Warning and Disclaimer
Every effort has been made to make this book as complete and as accurate as possible, but no warranty or fitness is implied. The information provided is on an “as is” basis. The author and the publisher shall have neither liability nor responsibility to any person or entity with respect to any loss or damages arising from the information contained in this book.

Bulk Sales
Pearson offers excellent discounts on this book when ordered in quantity for bulk purchases or special sales. For more information, please contact

U.S. Corporate and Government Sales
1-800-382-3419
corpsales@pearsontechgroup.com

For sales outside of the U.S., please contact
International Sales
international@pearson.com

| Role | Name |
|------|------|
| Acquisitions Editor | Mark Taber |
| Development Editor | Michael Thurston |
| Managing Editor | Sandra Schroeder |
| Project Editor | Mandie Frank |
| Indexer | Larry Sweazy |
| Proofreader | Kathy Ruiz |
| Technical Editor | Michael Trent |
| Publishing Coordinator | Vanessa Evans |
| Designer | Gary Adair |
| Compositor | Mark Shirar |

*To Roy and V, two people whom I dearly miss*

## Contents at a Glance

1 Introduction 1

## Part I The Objective-C Language

- 2 Programming in Objective-C 7
- 3 Classes, Objects, and Methods 27
- 4 Data Types and Expressions 51
- 5 Program Looping 69
- 6 Making Decisions 91
- 7 More on Classes 123
- 8 Inheritance 149
- 9 Polymorphism, Dynamic Typing, and Dynamic Binding 179
- 10 More on Variables and Data Types 197
- 11 Categories and Protocols 219
- 12 The Preprocessor 233
- 13 Underlying C Language Features 247

## Part II The Foundation Framework

- 14 Introduction to the Foundation Framework 305
- 15 Numbers, Strings, and Collections 309
- 16 Working with Files 369
- 17 Memory Management 397
- 18 Copying Objects 417
- 19 Archiving 429

## Part III Cocoa, Cocoa Touch, and the iOS SDK

- 20 Introduction to Cocoa and Cocoa Touch 445
- 21 Writing iOS Applications 449

## Appendixes

- A Glossary 481
- B Address Book Source Code 489
- Index 495

## Table of Contents

- 1 Introduction 1
  - What You Will Learn from This Book 2
  - How This Book Is Organized 3
  - Support 5
  - Acknowledgments 5

## Part I The Objective-C 2.0 Language

- 2 Programming in Objective-C 7
  - Compiling and Running Programs 7
  - Using Xcode 8
  - Using Terminal 15
  - Explanation of Your First Program 17
  - Displaying the Values of Variables 21
  - Summary 23

- 3 Classes, Objects, and Methods 27
  - What Is an Object, Anyway? 27
  - Instances and Methods 28
  - An Objective-C Class for Working with Fractions 30
  - The @interface Section 32
  - Choosing Names 33
  - Instance Variables 35
  - Class and Instance Methods 35
  - The @implementation Section 37
  - The program Section 38
  - Accessing Instance Variables and Data Encapsulation 45
  - Summary 48

- 4 Data Types and Expressions 51
  - Data Types and Constants 51
  - Type int 51
  - Type float 52
  - Type char 52
  - Qualifiers: long, short, unsigned, and signed 53
  - Type id 54
  - Arithmetic Expressions 55
    - Operator Precedence 55
    - Integer Arithmetic and the Unary Minus Operator 58
    - The Modulus Operator 60
    - Integer and Floating-Point Conversions 61
    - The Type Cast Operator 62
    - Assignment Operators 63
    - A Calculator Class 64

- 5 Program Looping 69
  - The for Statement 70
  - Keyboard Input 76
  - Nested for Loops 78
  - For Loop Variants 80
  - The while Statement 81
  - The do Statement 85
  - The break Statement 87
  - The continue Statement 87
  - Summary 88

- 6 Making Decisions 91
  - The if Statement 91
  - The if-else Construct 95
  - Compound Relational Tests 98
  - Nested if Statements 101
  - The else if Construct 102
  - The switch Statement 111
  - Boolean Variables 114
  - The Conditional Operator 118

- 7 More on Classes 123
  - Separate Interface and Implementation Files 123
  - Synthesized Accessor Methods 128
  - Accessing Properties Using the Dot Operator 129
  - Multiple Arguments to Methods 130
  - Methods Without Argument Names 132
  - Operations on Fractions 133
  - Local Variables 135
  - Method Arguments 136
  - The static Keyword 137
  - The self Keyword 140
  - Allocating and Returning Objects from Methods 141
  - Extending Class Definitions and the Interface File 146

- 8 Inheritance 149
  - It All Begins at the Root 149
  - Finding the Right Method 153
  - Extension Through Inheritance: Adding New Methods 154
  - A Point Class and Memory Allocation 157
  - The @class Directive 159
  - Classes Owning Their Objects 163
  - Overriding Methods 167
  - Which Method Is Selected? 169
  - Overriding the dealloc Method and the Keyword super 171
  - Extension Through Inheritance: Adding New Instance Variables 173
  - Abstract Classes 175

- 9 Polymorphism, Dynamic Typing, and Dynamic Binding 179
  - Polymorphism: Same Name, Different Class 179
  - Dynamic Binding and the id Type 182
  - Compile Time Versus Runtime Checking 184
  - The id Data Type and Static Typing 185
  - Argument and Return Types with Dynamic Typing 186
  - Asking Questions About Classes 187
  - Exception Handling Using @try 191
