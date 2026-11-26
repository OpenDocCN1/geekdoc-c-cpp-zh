
![](img/19a00b98cdaf1315f5049f842ec24c13_0_0.png)

## SAS® Functions by Example
### Second Edition
Ron Cody

The correct bibliographic citation for this manual is as follows: Cody, Ron. 2010. SAS® Functions by Example, Second Edition. Cary, NC: SAS Institute Inc.

## SAS® Functions by Example, Second Edition

Copyright © 2010, SAS Institute Inc., Cary, NC, USA

ISBN 978-1-60764-340-1

All rights reserved. Produced in the United States of America.

For a hard-copy book: No part of this publication may be reproduced, stored in a retrieval system, or transmitted, in any form or by any means, electronic, mechanical, photocopying, or otherwise, without the prior written permission of the publisher, SAS Institute Inc.

For a Web download or e-book: Your use of this publication shall be governed by the terms established by the vendor at the time you acquire this publication.

U.S. Government Restricted Rights Notice: Use, duplication, or disclosure of this software and related documentation by the U.S. government is subject to the Agreement with SAS Institute and the restrictions set forth in FAR 52.227-19, Commercial Computer Software-Restricted Rights (June 1987).

SAS Institute Inc., SAS Campus Drive, Cary, North Carolina 27513.

1st printing, March 2010

SAS® Publishing provides a complete selection of books and electronic products to help customers use SAS software to its fullest potential. For more information about our e-books, e-learning products, CDs, and hard-copy books, visit the SAS Publishing Web site at support.sas.com/publishing or call 1-800-727-3228.

SAS® and all other SAS Institute Inc. product or service names are registered trademarks or trademarks of SAS Institute Inc. in the USA and other countries. ® indicates USA registration.

Other brand and product names are registered trademarks or trademarks of their respective companies.

## Contents

- List of Programs vii
- Preface to the Second Edition xix
- Preface to the First Edition xxi
- Acknowledgments xxiii
- Introduction xxv

## Chapter 1 Character Functions 1

### Introduction 3
### Functions That Change the Case of Characters 5
### Functions That Remove Characters from Strings 11
### Functions That Search for Characters 16
### Functions That Extract Parts of Strings 46
### Functions That Join Two or More Strings Together 57
### Functions That Remove Blanks from Strings 70
### Functions That Compare Strings (Exact and "Fuzzy" Comparisons) 78
### Functions That Divide Strings into "Words" 97
### Functions That Substitute Letters or Words in Strings 106
### Functions That Compute the Length of Strings 111
### Functions That Count the Number of Letters or Substrings in a String 114
### Miscellaneous String Functions 121

## Chapter 2 Perl Regular Expressions 143

### Introduction 143
### A Brief Tutorial on Perl Regular Expressions 144
### Function That Defines a Regular Expression 150
### Functions That Locate Text Patterns 152
### Function That Substitutes One String for Another 168
### Function That Releases Memory Used by a Regular Expression 171

## Chapter 3 Sort Functions 173

### Introduction 173
### Function That Sorts Numeric Values 174
### Function That Sorts Character Values 176

## Chapter 4 Date and Time Functions 179

### Introduction 180
### Functions That Create SAS Date, Datetime, and Time Values 180
### Functions That Extract the Year, Month, Day, etc., from a SAS Date 188
### Functions That Extract Hours, Minutes, and Seconds from SAS Datetimes and Time Values 192
### Functions That Extract the Date or Time from SAS Datetime Values 195
### Functions That Work with Date, Datetime, and Time Intervals 197
### Function That Computes Dates of Standard Holidays 212
### Functions That Work with Julian Dates 214

## Chapter 5 Array Functions 219

### Introduction 219

## Chapter 6 Truncation Functions 225

### Introduction 225
### Functions That Round and Truncate Numerical Values 226
### Function That Returns SAS Numerical Values Stored in Fewer than 8 Bytes 234

## Chapter 7 Descriptive Statistics Functions 237

### Introduction 238
### Functions That Determine the Number of Missing and Non-missing Values in a List of SAS Variables 238
### Functions That Compute Sums, Means, and Medians 241
### Functions That Compute the Spread or Dispersion of Data Values 244
### Functions That Determine the Ordering of Data Values 247

## Chapter 8 Mathematical and Numeric Functions 267

### Introduction 267
### Commonly Used Mathematical Functions 268
### Functions That Work with Exponentiation and Logarithms 276
### Factorial and Gamma Functions 279
### Miscellaneous Functions 282

## Chapter 9 Random Number Functions 287

### Introduction 287
### Functions That Generate Uniform Random Numbers 290
### Functions That Generate Normally Distributed Numbers 303
### A Function That Generates Random Numbers from a Wide Variety of Probability Distributions 310

## Chapter 10 Special Functions 315

### Introduction 315
### Functions That Obtain Values from Previous Observations 315
### Functions That Perform Character-to-Numeric or Numeric-to-Character Conversion 321
### Function That Sets Variable Values to a SAS Missing Value 333

## Chapter 11 State and ZIP Code Functions 335

### Introduction 335
### Functions That Convert FIPS Codes 336
### Functions That Convert State Codes 339
### Functions That Convert ZIP Codes 341
### Functions That Compute Geographical Distance 346

## Chapter 12 Trigonometric Functions 351

### Introduction 351
### Three Basic Trigonometric Functions 351
### Three Inverse Trigonometric Functions 355

## Chapter 13 Macro Functions 359

### Introduction 359

## Chapter 14 SAS File I/O Functions 371

### Introduction 371
### Functions That Determine if SAS Data Sets Exist, and That Open and Close Files 373
### Functions That Return SAS Data Set Characteristics 375
### Functions That Return Variable Information 381

## Chapter 15 Variable Information Functions 391

### Introduction 391
### Functions That Determine SAS Variable Information 392
### Functions That Determine Format Information 403
### Functions That Determine Informat Information 406

## Chapter 16 Bitwise Logical Functions 411

### Introduction 411

## List of Functions 421

## Index 429

## List of Programs

### Chapter 1

- Program 1.1: How SAS determines storage lengths of character variables 3
- Program 1.2: Running PROC CONTENTS to determine storage lengths 4
- Program 1.3: Changing lowercase to uppercase for all character variables in a data set 6
- Program 1.4: Program to demonstrate the LOWCASE function 8
- Program 1.5: Capitalizing the first letter of each word in a string 9
- Program 1.6: Program to capitalize the first letter of each word in a string 10
- Program 1.7: Using the COMPBL function to convert multiple blanks to a single blank 11
- Program 1.8: Removing dashes and parentheses from phone numbers 13
- Program 1.9: Converting Social Security numbers from character to numeric 14
- Program 1.10: Counting the number of digits in a string 15
- Program 1.11: Demonstrating the "ANY" character functions 24
- Program 1.12: Using the functions ANYDIGIT and ANYSPACE to find the first number in a string 25
- Program 1.13: Demonstrating the "NOT" character functions 31
- Program 1.14: Using the FIND and FINDC functions to search for strings and characters 35
- Program 1.15: Converting numeric values of mixed units (e.g., kg and lbs) to a single numeric quantity 36
- Program 1.16: Searching for one of several characters in a character variable 37
- Program 1.17: Demonstrating the o modifier with FIND 38
- Program 1.18: Searching for a word using the FINDW function 40
- Program 1.19: Reading dates in a mixture of formats 43
- Program 1.20: Using the VERIFY function to check for invalid character data values 45
- Program 1.21: Extracting portions of a character value and creating a character variable and a numeric value 47
- Program 1.22: Extracting the last two characters from a string, regardless of the length 48
- Program 1.23: Using the SUBSTR function to "unpack" a string 49
- Program 1.24: Demonstrating the SUBSTR function on the left-hand side of the equal sign 51
- Program 1.25: Demonstrating the unique features of the SUBSTRN function 53
- Program 1.26: Demonstrating the CHAR function 55
- Program 1.27: Demonstrating the FIRST function 56
- Program 1.28: Demonstrating the three concatenation CALL routines 61
- Program 1.29: Demonstrating the five concatenation functions 68
- Program 1.30: Left-aligning text values from variables read with the $CHAR informat 71
- Program 1.31: Right-aligning text values 72
- Program 1.32: Creating a program to concatenate first, middle, and last names into a single variable 74
- Program 1.33: Demonstrating the difference between the TRIM and TRIMN functions 76
- Program 1.34: Using the STRIP function to strip both leading and trailing blanks from a string 77
- Program 1.35: Comparing two strings using the COMPARE function 80
- Program 1.36: Using the COMPGED function with a SAS n-literal 84
