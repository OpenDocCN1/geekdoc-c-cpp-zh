
```
scala> 1+2
res0: Int = 3
scala> "Welcome to Scala"
```

## INTRODUCTION TO THE ART OF PROGRAMMING USING SCALA

```
def dot(v1:Array[Double], v2:Array[Double]):Double = (v1,v2).zipped.map(_ * _).sum
```

Mark C. Lewis

```
def factorial(n:BigInt):BigInt = if(n<2) 1 else n*factorial(n-1)
```

## INTRODUCTION TO THE ART OF PROGRAMMING USING SCALA

## CHAPMAN & HALL/CRC TEXTBOOKS IN COMPUTING

Series Editors

## John Impagliazzo

Professor Emeritus, Hofstra University

## Andrew McGettrick

Department of Computer and Information Sciences University of Strathclyde

## Aims and Scope

This series covers traditional areas of computing, as well as related technical areas, such as software engineering, artificial intelligence, computer engineering, information systems, and information technology. The series will accommodate textbooks for undergraduate and graduate students, generally adhering to worldwide curriculum standards for professional societies. The editors wish to encourage innovative and imaginative ideas; proposals are welcome to help expand the boundaries of computing. The editors are looking for titles that provide grounding and imaginative perspectives on aspects of computing: present topics in a new and exciting context; open up opportunities for emerging areas, such as multi-media, security, and mobile systems; capture new developments and applications in emerging fields of computing; and address topics that provide support for computing, such as mathematics, statistics, life and physical sciences, and business.

## Published Titles

- Pascal Hitzler, Markus Krötzsch, and Sebastian Rudolph, Foundations of Semantic Web Technologies
- Uvais Qidwai and C.H. Chen, Digital Image Processing: An Algorithmic Approach with MATLAB®
- Henrik Bærbak Christensen, Flexible, Reliable Software: Using Patterns and Agile Development
- John S. Conery, Explorations in Computing: An Introduction to Computer Science
- Lisa C. Kaczmarczyk, Computers and Society: Computing for Good
- Mark J. Johnson, A Concise Introduction to Programming in Python
- Paul Anderson, Web 2.0 and Beyond: Principles and Technologies
- Henry M. Walker, The Tao of Computing, Second Edition
- Mark C. Lewis, Introduction to the Art of Programming Using Scala

## INTRODUCTION TO THE ART OF PROGRAMMING USING SCALA

Mark C. Lewis

CRC Press
Taylor & Francis Group
6000 Broken Sound Parkway NW, Suite 300
Boca Raton, FL 33487-2742

© 2013 by Taylor & Francis Group, LLC
CRC Press is an imprint of Taylor & Francis Group, an Informa business

No claim to original U.S. Government works

Version Date: 20120822
International Standard Book Number-13: 978-1-4398-9667-9 (eBook - PDF)

This book contains information obtained from authentic and highly regarded sources. Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, please access www.copyright.com (http://www.copyright.com/) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400. CCC is a not-for-profit organization that provides licenses and registration for a variety of users. For organizations that have been granted a photocopy license by the CCC, a separate system of payment has been arranged.

Trademark Notice: Product or corporate names may be trademarks or registered trademarks, and are used only for identification and explanation without intent to infringe.

Visit the Taylor & Francis Web site at
http://www.taylorandfrancis.com
and the CRC Press Web site at
http://www.crcpress.com

## Contents

- List of Figures ...... xix
- List of Tables ...... xxv
- Acknowledgments ...... xxvii
- Preface ...... xxix

## I Introductory Concepts ...... 1

## 1 Basics of Computers, Computing, and Programming ...... 3

- 1.1 History ...... 3
- 1.2 Hardware ...... 5
- 1.3 Software ...... 7
- 1.4 Nature of Programming ...... 9
- 1.5 Programming Paradigms ...... 11
- 1.5.1 Imperative Programming ...... 11
- 1.5.2 Functional Programming ...... 11
- 1.5.3 Object-Oriented Programming ...... 12
- 1.5.4 Logic Programming ...... 13
- 1.5.5 Nature of Scala ...... 13
- 1.6 End of Chapter Material ...... 13
- 1.6.1 Summary of Concepts ...... 13
- 1.6.2 Exercises ...... 14
- 1.6.3 Projects ...... 14

## 2 Getting to Know the Tools ...... 17

- 2.1 Unix/Linux (includes Mac OS X) ...... 18
- 2.1.1 Command-Line ...... 18
- 2.1.1.1 Files and Directories ...... 18
- 2.1.1.2 Aside ...... 22
- 2.1.1.3 Helpful Tips ...... 23
- 2.1.1.4 Permissions ...... 24
- 2.1.1.5 Compression/Archiving ...... 26
- 2.1.1.6 Remote ...... 27
- 2.1.1.7 Other Commands ...... 29
- 2.1.2 I/O Redirection ...... 30
- 2.1.3 Text Editors (vi/vim) ...... 31
- 2.2 Windows ...... 33
- 2.2.1 Command-Line ...... 34
- 2.2.1.1 Files and Directories ...... 34
- 2.2.2 Text Editors ...... 36
- 2.2.2.1 Edit ...... 36
- 2.2.2.2 Notepad ...... 36
- 2.2.2.3 Others ...... 36
- 2.2.3 Other Commands ...... 37
- 2.3 Scala Tools ...... 38
- 2.4 End of Chapter Material ...... 40
- 2.4.1 Summary of Concepts ...... 40
- 2.4.2 Exercises ...... 41

## 3 Scala Basics ...... 43

- 3.1 Expressions, Types, and Basic Math ...... 43
- 3.2 Objects and Methods ...... 46
- 3.3 Other Basic Types ...... 48
- 3.4 Back to the Numbers ...... 50
- 3.4.1 Binary Arithmetic ...... 52
- 3.4.2 Negative Numbers in Binary ...... 53
- 3.4.3 Other Integer Types ...... 54
- 3.4.4 Octal and Hexadecimal ...... 55
- 3.4.5 Non-Integer Numbers ...... 56
- 3.5 The math Object ...... 57
- 3.6 Details of Char and String ...... 58
- 3.7 Naming Values and Variables ...... 59
- 3.8 Sequential Execution ...... 63
- 3.8.1 Comments ...... 64
- 3.9 A Tip for Learning to Program ...... 64
- 3.10 End of Chapter Material ...... 65
- 3.10.1 Problem-Solving Approach ...... 65
- 3.10.2 Summary of Concepts ...... 66
- 3.10.3 Self-Directed Study ...... 67
- 3.10.4 Exercises ...... 68

## 4 Conditionals ...... 71

- 4.1 Motivating Example ...... 71
- 4.2 The if Expression ...... 72
- 4.3 Comparisons ...... 75
- 4.4 Boolean Logic ...... 76
- 4.5 Bigger Expressions ...... 79
- 4.6 End of Chapter Material ...... 83
- 4.6.1 Problem-Solving Approach ...... 83
- 4.6.2 Summary of Concepts ...... 84
- 4.6.3 Self-Directed Study ...... 84
- 4.6.4 Exercises ...... 85
- 4.6.5 Projects ...... 87

## 5 Functions ...... 89

- 5.1 Motivating Example ...... 89
- 5.2 Function Refresher ...... 90
- 5.3 Making and Using Functions ...... 91
- 5.4 Problem Decomposition ...... 95
- 5.5 Functional Literals ...... 100
- 5.6 Non-Functional Functions/Procedures ...... 101
