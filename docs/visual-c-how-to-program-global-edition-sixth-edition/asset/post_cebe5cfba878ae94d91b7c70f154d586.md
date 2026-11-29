
## Visual C# How to Program

## SIXTH EDITION

Paul Deitel • Harvey Deitel

## GLOBAL EDITION

![](img/0bb58a0bf8cd9ce396869b1f2d921360_0_0.png)

## Pearson

## Visual C#®

![](img/0bb58a0bf8cd9ce396869b1f2d921360_1_0.png)

## HOW TO PROGRAM

This page intentionally left blank

## Visual C#

## HOW TO PROGRAM

SIXTH EDITION
GLOBAL EDITION

Paul Deitel
Harvey Deitel
Deitel & Associates, Inc.

Pearson

Vice President, Editorial Director: Marcia Horton

Acquisition Editor: Travis Johnson

Editorial Assistant: Kristy Aldana

Acquisitions Editor, Global Editions: Saurabh Maheshwari

VP of Marketing: Christy Leko

Field Marketing Manager: Demetrius Hall

Marketing Assistant: Jon Bryant

Director of Product Management: Erin Gregg

Senior Lead Product Management: Scott Disanno

Program Manager: Carole Snyder

Project Manager: Robert Engelhardt

Project Editor, Global Editions: K.K. Neelakantan

Manufacturing Buyer, Higher Ed | RD Donnelley: Maura Zaldivar-Garcia

Senior Manufacturing Controller, Global Editions: Trudy Kimber

Media Developer, Global Editions: Ylfram Ksmar

Cover Design: Lumina Datamatics

R&P Designer: Ben Ferrini

Inventory Manager: Ann Lam

Cover Photo Credit: © Pichugin Dmitriy/Shutterstock.com

Credits and acknowledgments borrowed from other sources and reproduced, with permission, in this textbook appear on page 6.

The authors and publisher of this book have used their best efforts in preparing this book. These efforts include the development, research, and testing of the theories and programs to determine their effectiveness. The authors and publisher make no warranty of any kind, expressed or implied, with regard to these programs or the documentation contained in this book. The authors and publisher shall not be liable in any event for incidental or consequential damages in connection with, or arising out of, the furnishing, performance, or use of these programs.

Pearson Education Limited
Edinburgh Gate
Harlow
Essex CM20 2JE
England
and Associated Companies throughout the world
Visit us on the World Wide Web at:
www.pearsonglobaleditions.com
© Pearson Education Limited 2018

The rights of Paul Deitel and Harvey Deitel to be identified as the authors of this work have been asserted by them in accordance with the Copyright, Designs and Patents Act 1988.

Authorized adaptation from the United States edition, entitled Visual C# How to Program, 6th Edition, ISBN 978-0-13-460154-5 by Paul Deitel and Harvey Deitel published by Pearson Education © 2017.

All rights reserved. No part of this publication may be reproduced, stored in a retrieval system, or transmitted, in any form or by any means, electronic, mechanical, photocopying, recording or otherwise, without either the prior written permission of the publisher, or a licence permitting restricted copying in the United Kingdom issued by the Copyright Licensing Agency Ltd, Saffron House, 6-10 Kirby Street, London EC1N 8TS.

All trademarks used herein are the property of their respective owners. The use of any trademark in this text does not vest in the author or publisher any trademark ownership rights in such trademarks, nor does the use of such trademarks imply any affiliation with or endorsement of this book by such owners.

British Library Cataloguing-in-Publication Data
A catalogue record for this book is available from the British Library

10 9 8 7 6 5 4 3 2 1
ISBN-10: 1-292-15346-6
ISBN-13: 978-1-292-15346-9

Typeset by GEX Publishing Services
Printed and bound in Malaysia

In memory of William Siebert, Professor Emeritus of Electrical Engineering and Computer Science at MIT:
Your use of visualization techniques in your Signals and Systems lectures inspired the way generations of engineers, computer scientists, educators and authors present their work.
Harvey and Paul Deitel

## Trademarks

DEITEL and the double-thumbs-up bug are registered trademarks of Deitel and Associates, Inc.

Microsoft® Windows®, and Microsoft Visual C#® are registered trademarks of the Microsoft Corporation in the U.S.A. And other countries. This book is not sponsored or endorsed by or affiliated with the Microsoft Corporation.

UNIX is a registered trademark of The Open Group.

Throughout this book, trademarks are used. Rather than put a trademark symbol in every occurrence of a trademarked name, we state that we are using the names in an editorial fashion only and to the benefit of the trademark owner, with no intention of infringement of the trademark.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_7_0.png)

## Preface 23

## Before You Begin 37

## 1 Introduction to Computers, the Internet and Visual C# 41

- 1.1 Introduction 42
- 1.2 Computers and the Internet in Industry and Research 42
- 1.3 Hardware and Software 45
- 1.3.1 Moore's Law 45
- 1.3.2 Computer Organization 46
- 1.4 Data Hierarchy 47
- 1.5 Machine Languages, Assembly Languages and High-Level Languages 50
- 1.6 Object Technology 51
- 1.7 Internet and World Wide Web 53
- 1.8 C# 55
- 1.8.1 Object-Oriented Programming 56
- 1.8.2 Event-Driven Programming 56
- 1.8.3 Visual Programming 56
- 1.8.4 Generic and Functional Programming 56
- 1.8.5 An International Standard 57
- 1.8.6 C# on Non-Windows Platforms 57
- 1.8.7 Internet and Web Programming 57
- 1.8.8 Asynchronous Programming with async and await 57
- 1.8.9 Other Key Programming Languages 58
- 1.9 Microsoft's .NET 60
- 1.9.1 .NET Framework 60
- 1.9.2 Common Language Runtime 60
- 1.9.3 Platform Independence 61
- 1.9.4 Language Interoperability 61
- 1.10 Microsoft's Windows® Operating System 61
- 1.11 Visual Studio Integrated Development Environment 63
- 1.12 Painter Test-Drive in Visual Studio Community 63

## 2 Introduction to Visual Studio and Visual Programming 73

- 2.1 Introduction 74
- 2.2 Overview of the Visual Studio Community 2015 IDE 74
- 2.2.1 Introduction to Visual Studio Community 2015 74
- 2.2.2 Visual Studio Themes 75
- 2.2.3 Links on the Start Page 75
- 2.2.4 Creating a New Project 76
- 2.2.5 New Project Dialog and Project Templates 77
- 2.2.6 Forms and Controls 78
- 2.3 Menu Bar and Toolbar 79
- 2.4 Navigating the Visual Studio IDE 82
- 2.4.1 Solution Explorer 83
- 2.4.2 Toolbox 84
- 2.4.3 Properties Window 84
- 2.5 Help Menu and Context-Sensitive Help 86
- 2.6 Visual Programming: Creating a Simple App that Displays Text and an Image 87
- 2.7 Wrap-Up 96
- 2.8 Web Resources 97

## 3 Introduction to C# App Programming 105

- 3.1 Introduction 106
- 3.2 Simple App: Displaying a Line of Text 106
- 3.2.1 Comments 107
- 3.2.2 using Directive 108
- 3.2.3 Blank Lines and Whitespace 109
- 3.2.4 Class Declaration 109
- 3.2.5 Main Method 111
- 3.2.6 Displaying a Line of Text 111
- 3.2.7 Matching Left ({) and Right (}) Braces 112
- 3.3 Creating a Simple App in Visual Studio 112
- 3.3.1 Creating the Console App 112
- 3.3.2 Changing the Name of the App File 114
- 3.3.3 Writing Code and Using IntelliSense 114
- 3.3.4 Compiling and Running the App 116
- 3.3.5 Errors, Error Messages and the Error List Window 117
- 3.4 Modifying Your Simple C# App 117
- 3.4.1 Displaying a Single Line of Text with Multiple Statements 118
- 3.4.2 Displaying Multiple Lines of Text with a Single Statement 118
- 3.5 String Interpolation 120
- 3.6 Another C# App: Adding Integers 121
- 3.6.1 Declaring the int Variable number1 122
- 3.6.2 Declaring Variables number2 and sum 123
- 3.6.3 Prompting the User for Input 123
- 3.6.4 Reading a Value into Variable number1 123
- 3.6.5 Prompting the User for Input and Reading a Value into number2 124
- 3.6.6 Summing number1 and number2 124
- 3.6.7 Displaying the sum with string Interpolation 125
- 3.6.8 Performing Calculations in Output Statements 125
- 3.7 Memory Concepts 125
- 3.8 Arithmetic 126
- 3.8.1 Arithmetic Expressions in Straight-Line Form 127
- 3.8.2 Parentheses for Grouping Subexpressions 127
- 3.8.3 Rules of Operator Precedence 127
- 3.8.4 Sample Algebraic and C# Expressions 128
- 3.8.5 Redundant Parentheses 129
- 3.9 Decision Making: Equality and Relational Operators 129
- 3.10 Wrap-Up 134

## 4 Introduction to Classes, Objects, Methods and strings 146

- 4.1 Introduction 147
- 4.2 Test-Driving an Account Class 148
- 4.2.1 Instantiating an Object—Keyword new 148
- 4.2.2 Calling Class Account's getName Method 149
- 4.2.3 Inputting a Name from the User 149
- 4.2.4 Calling Class Account's SetName Method 150
- 4.3 Account Class with an Instance Variable and Set and Get Methods 150
- 4.3.1 Account Class Declaration 150
- 4.3.2 Keyword class and the Class Body 151
- 4.3.3 Instance Variable name of Type string 151
- 4.3.4 SetName Method 152
- 4.3.5 GetName Method 154
- 4.3.6 Access Modifiers private and public 154
- 4.3.7 Account UML Class Diagram 155
- 4.4 Creating, Compiling and Running a Visual C# Project with Two Classes 156
- 4.5 Software Engineering with Set and Get Methods 157
- 4.6 Account Class with a Property Rather Than Set and Get Methods 158
- 4.6.1 Class AccountTest Using Account's Name Property 158
- 4.6.2 Account Class with an Instance Variable and a Property 160
- 4.6.3 Account UML Class Diagram with a Property 162
- 4.7 Auto-Implemented Properties 162
- 4.8 Account Class: Initializing Objects with Constructors 163
- 4.8.1 Declaring an Account Constructor for Custom Object Initialization 163
- 4.8.2 Class AccountTest: Initializing Account Objects When They're Created 164
