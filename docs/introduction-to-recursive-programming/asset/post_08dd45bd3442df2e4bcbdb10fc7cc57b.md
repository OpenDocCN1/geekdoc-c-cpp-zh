
## Introduction to Recursive Programming

Manuel Rubio-Sánchez

![](img/b600ed831cda07dfedb629b85747f559_0_0.png)

CRC Press Taylor & Francis Group A CHAPMAN & HALL BOOK

![](img/b600ed831cda07dfedb629b85747f559_0_1.png)

## Introduction to Recursive Programming

![](img/b600ed831cda07dfedb629b85747f559_2_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Introduction to Recursive Programming

Manuel Rubio-Sánchez

CRC Press
Taylor & Francis Group
Boca Raton London New York

CRC Press is an imprint of Taylor & Francis Group, an informa business
A CHAPMAN & HALL BOOK

CRC Press
Taylor & Francis Group
6000 Broken Sound Parkway NW, Suite 300
Boca Raton, FL 33487-2742

© 2018 by Taylor & Francis Group, LLC
CRC Press is an imprint of Taylor & Francis Group, an Informa business

No claim to original U.S. Government works

Printed on acid-free paper
Version Date: 20170817

International Standard Book Number-13: 978-1-4987-3528-5 (Paperback)
International Standard Book Number-13: 978-1-138-10521-8 (Hardback)

This book contains information obtained from authentic and highly regarded sources. Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, please access www.copyright.com (http://www.copyright.com/) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400. CCC is a not-for-profit organization that provides licenses and registration for a variety of users. For organizations that have been granted a photocopy license by the CCC, a separate system of payment has been arranged.

Trademark Notice: Product or corporate names may be trademarks or registered trademarks, and are used only for identification and explanation without intent to infringe.

Visit the Taylor & Francis Web site at
http://www.taylorandfrancis.com
and the CRC Press Web site at
http://www.crcpress.com

## *To the future generations*

![](img/b600ed831cda07dfedb629b85747f559_6_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

## Contents

- PREFACE xv
- LIST OF FIGURES xxi
- LIST OF TABLES xxii
- LIST OF LISTINGS xxiii
- CHAPTER 1 • Basic Concepts of Recursive Programming 1
  - 1.1 RECOGNIZING RECURSION 1
  - 1.2 PROBLEM DECOMPOSITION 7
  - 1.3 RECURSIVE CODE 14
  - 1.4 INDUCTION 20
    - 1.4.1 Mathematical proofs by induction 20
    - 1.4.2 Recursive leap of faith 22
    - 1.4.3 Imperative vs. declarative programming 25
  - 1.5 RECURSION VS. ITERATION 25
  - 1.6 TYPES OF RECURSION 27
    - 1.6.1 Linear recursion 27
    - 1.6.2 Tail recursion 27
    - 1.6.3 Multiple recursion 28
    - 1.6.4 Mutual recursion 28
    - 1.6.5 Nested recursion 29
  - 1.7 EXERCISES 29
- CHAPTER 2 • Methodology for Recursive Thinking 31
  - 2.1 TEMPLATE FOR DESIGNING RECURSIVE ALGORITHMS 31
  - 2.2 SIZE OF THE PROBLEM 32
  - 2.3 BASE CASES 34
  - 2.4 PROBLEM DECOMPOSITION 37
  - 2.5 RECURSIVE CASES, INDUCTION, AND DIAGRAMS 41
    - 2.5.1 Thinking recursively through diagrams 41
    - 2.5.2 Concrete instances 45
    - 2.5.3 Alternative notations 47
    - 2.5.4 Procedures 47
    - 2.5.5 Several subproblems 49
  - 2.6 TESTING 52
  - 2.7 EXERCISES 55
- CHAPTER 3 • Runtime Analysis of Recursive Algorithms 57
  - 3.1 MATHEMATICAL PRELIMINARIES 57
    - 3.1.1 Powers and logarithms 58
    - 3.1.2 Binomial coefficients 58
    - 3.1.3 Limits and L'Hopital's rule 59
    - 3.1.4 Sums and products 60
    - 3.1.5 Floors and ceilings 66
    - 3.1.6 Trigonometry 66
    - 3.1.7 Vectors and matrices 67
  - 3.2 COMPUTATIONAL TIME COMPLEXITY 70
    - 3.2.1 Order of growth of functions 71
    - 3.2.2 Asymptotic notation 73
  - 3.3 RECURRENCE RELATIONS 76
    - 3.3.1 Expansion method 80
    - 3.3.2 General method for solving difference equations 89
  - 3.4 EXERCISES 101
- CHAPTER 4 • Linear Recursion I: Basic Algorithms 105
  - 4.1 ARITHMETIC OPERATIONS 106
    - 4.1.1 Power function 106
    - 4.1.2 Slow addition 110
    - 4.1.3 Double sum 113
  - 4.2 BASE CONVERSION 115
    - 4.2.1 Binary representation of a nonnegative integer 115
    - 4.2.2 Decimal to base b conversion 117
  - 4.3 STRINGS 119
    - 4.3.1 Reversing a string 119
    - 4.3.2 Is a string a palindrome? 120
  - 4.4 ADDITIONAL PROBLEMS 121
    - 4.4.1 Selection sort 121
    - 4.4.2 Horner's method for evaluating polynomials 124
    - 4.4.3 A row of Pascal's triangle 125
    - 4.4.4 Ladder of resistors 127
  - 4.5 EXERCISES 129
- CHAPTER 5 • Linear Recursion II: Tail Recursion 133
  - 5.1 BOOLEAN FUNCTIONS 134
    - 5.1.1 Does a nonnegative integer contain a particular digit? 134
    - 5.1.2 Equal strings? 136
  - 5.2 SEARCHING ALGORITHMS FOR LISTS 139
    - 5.2.1 Linear search 139
    - 5.2.2 Binary search in a sorted list 142
  - 5.3 BINARY SEARCH TREES 143
    - 5.3.1 Searching for an item 144
    - 5.3.2 Inserting an item 147
  - 5.4 PARTITIONING SCHEMES 148
    - 5.4.1 Basic partitioning scheme 149
    - 5.4.2 Hoare's partitioning method 150
  - 5.5 THE QUICKSELECT ALGORITHM 155
  - 5.6 BISECTION ALGORITHM FOR ROOT FINDING 157
  - 5.7 THE WOODCUTTER PROBLEM 158
  - 5.8 EUCLID'S ALGORITHM 164
  - 5.9 EXERCISES 167
- CHAPTER 6 • Multiple Recursion I: Divide and Conquer 171
  - 6.1 IS A LIST SORTED IN ASCENDING ORDER? 172
  - 6.2 SORTING 173
    - 6.2.1 The merge sort algorithm 174
    - 6.2.2 The quicksort algorithm 177
  - 6.3 MAJORITY ELEMENT IN A LIST 180
  - 6.4 FAST INTEGER MULTIPLICATION 183
  - 6.5 MATRIX MULTIPLICATION 186
    - 6.5.1 Divide and conquer matrix multiplication 187
    - 6.5.2 Strassen's matrix multiplication algorithm 190
  - 6.6 THE TROMINO TILING PROBLEM 191
  - 6.7 THE SKYLINE PROBLEM 196
  - 6.8 EXERCISES 203
- CHAPTER 7 • Multiple Recursion II: Puzzles, Fractals, and More... 205
  - 7.1 SWAMP TRAVERSAL 205
  - 7.2 TOWERS OF HANOI 209
  - 7.3 TREE TRAVERSALS 213
    - 7.3.1 Inorder traversal 215
    - 7.3.2 Preorder and postorder traversals 216
  - 7.4 LONGEST PALINDROME SUBSTRING 217
  - 7.5 FRACTALS 220
    - 7.5.1 Koch snowflake 220
    - 7.5.2 Sierpiński's carpet 224
  - 7.6 EXERCISES 226
- CHAPTER 8 • Counting Problems 235
  - 8.1 PERMUTATIONS 236
  - 8.2 VARIATIONS WITH REPETITION 238
  - 8.3 COMBINATIONS 240
  - 8.4 STAIRCASE CLIMBING 242
  - 8.5 MANHATTAN PATHS 244
  - 8.6 CONVEX POLYGON TRIANGULATIONS 245
  - 8.7 CIRCLE PYRAMIDS 248
  - 8.8 EXERCISES 250
- CHAPTER 9 • Mutual Recursion 253
  - 9.1 PARITY OF A NUMBER 254
  - 9.2 MULTIPLAYER GAMES 255
  - 9.3 RABBIT POPULATION GROWTH 256
    - 9.3.1 Adult and baby rabbit pairs 257
    - 9.3.2 Rabbit family tree 258
  - 9.4 WATER TREATMENT PLANTS PUZZLE 263
    - 9.4.1 Water flow between cities 263
    - 9.4.2 Water discharge at each city 265
  - 9.5 CYCLIC TOWERS OF HANOI 268
  - 9.6 GRAMMARS AND RECURSIVE DESCENT PARSERS 273
    - 9.6.1 Tokenization of the input string 274
    - 9.6.2 Recursive descent parser 279
  - 9.7 EXERCISES 288
- CHAPTER 10 • Program Execution 291
  - 10.1 CONTROL FLOW BETWEEN SUBROUTINES 292
  - 10.2 RECURSION TREES 297
    - 10.2.1 Runtime analysis 303
  - 10.3 THE PROGRAM STACK 305
    - 10.3.1 Stack frames 306
    - 10.3.2 Stack traces 309
    - 10.3.3 Computational space complexity 310
    - 10.3.4 Maximum recursion depth and stack overflow errors 312
    - 10.3.5 Recursion as an alternative to a stack data structure 313
  - 10.4 MEMOIZATION AND DYNAMIC PROGRAMMING 317
    - 10.4.1 Memoization 317
    - 10.4.2 Dependency graph and dynamic programming 322
  - 10.5 EXERCISES 325
- CHAPTER 11 • Tail Recursion Revisited and Nested Recursion 333
  - 11.1 TAIL RECURSION VS. ITERATION 333
  - 11.2 TAIL RECURSION BY THINKING ITERATIVELY 337
    - 11.2.1 Factorial 337
    - 11.2.2 Decimal to base b conversion 340
  - 11.3 NESTED RECURSION 342
    - 11.3.1 The Ackermann function 342
    - 11.3.2 The McCarthy 91 function 342
    - 11.3.3 The digital root 343
  - 11.4 TAIL AND NESTED RECURSION THROUGH FUNCTION GENERALIZATION 344
    - 11.4.1 Factorial 345
    - 11.4.2 Decimal to base b conversion 348
  - 11.5 EXERCISES 350
- CHAPTER 12 • Multiple Recursion III: Backtracking 353
  - 12.1 INTRODUCTION 354
    - 12.1.1 Partial and complete solutions 354
    - 12.1.2 Recursive structure 356
  - 12.2 GENERATING COMBINATORIAL ENTITIES 358
