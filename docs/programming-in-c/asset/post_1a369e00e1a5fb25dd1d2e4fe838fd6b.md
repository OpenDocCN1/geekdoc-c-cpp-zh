
## Programming in C

This Page has been intentionally left blank

## Programming in C

## Second Edition

Dr R Subburaj
Professor & Consultant
Department of IT
SRM University, Chennai

![](img/87f4be1ee3faa964aa0d76e3921b5da8_2_0.png)

VIKAS® PUBLISHING HOUSE PVT LTD

## VIKAS® PUBLISHING HOUSE PVT LTD
E-28, Sector-8, Noida-201301 (UP) India
Phone : +91-120-4708900 • Fax : +91-120-4078999
Registered Office: 576, Masjid Road, Jangpura, New Delhi-110014. India
E-mail : helpline@vikaspublishing.com • Website : www.vikaspublishing.com

- Ahmedabad : 305, Grand Monarch, 100 Ft Shyamal Road, Near Seema Hall, Ahmedabad-380015 • Ph. : 91-79-65524404
- Bengaluru : First Floor, N S Bhavan, 4th Cross, 4th Block, East of Gandhi Nagar, Bangalore-560009 • Ph. : 91-80-42244000 • 22204630
- Chennai : E-12, Nelson Chambers, 115, Nelson Manickam Road, Aminjikarai, Chennai-600029 • Ph. : +91-44-23745447, 23746090
- Hyderabad : Aashraya Mansion, Flat-G (G.F.), 3-6-361/8, Street No. 20, Himayathnagar, Hyderabad-500029 • Ph. : +91-40-23261088 • 23261089 • 23269893
- Kolkata : 6B, Bentinck Building, 1st Floor, 10B Bentinck Street • Ph. : +91-33-22369788
- Mumbai : 6768, 3rd Floor, Aditya Industrial Estate, Chincholi Bunder, Behind Baji Indl. Estate & Everest Mall, Malad (West), Mumbai-400064 • Ph. : +91-22-28772545, 28768301
- Patna : Flat No. 101, 5th Rain Tower, Beside Chitragupta Bridge, Kurji Hospital Main Rd, Kankarbagh, Patna-800020 • Ph. : +91-612-2351147

Programming in C
ISBN: 978-93259-8118-8

First Published 2000
Second Edition 2014
First Reprint 2015

Vikas® is the registered trademark of Vikas Publishing House Pvt Ltd
Copyright © Vikas® Publishing House Pvt Ltd., 2000, 2014

All rights reserved. No part of this publication which is material protected by this copyright notice may be reproduced or transmitted or utilized or stored in any form or by any means now known or hereafter invented, electronic, digital or mechanical, including photocopying, scanning, recording or by any information storage or retrieval system, without prior written permission from the publisher.

Information contained in this book has been published by VIKAS® Publishing House Pvt Ltd and has been obtained by its Authors from sources believed to be reliable and are correct to the best of their knowledge. However, the Publisher and its Authors shall in no event be liable for any errors, omissions or damages arising out of use of this information and specifically disclaim any implied warranties or merchantability or fitness for any particular use. Disputes if any are subject to Delhi Jurisdiction only.

## *Dedicated to*

my dear sons

Prabhu and Kumar

This Page has been intentionally left blank

## Preface to the Second Edition

The first edition of the book was released in the year 2000 after the burst of the Y2K bubble with the world continuing to function as ever before. The book received wide patronage led by India’s leading newspaper, The Hindu’s, positive review entitled “C without tears”. C continues to remain the much sought-after programming language in many path-breaking developments in the field of computer science such as vibrant social media, e-commerce, e-banking, mobile banking, cloud computing, Internet of Things, Big Data Analytics. C remains as popular as ever, plugging away in the background, quietly powering much of the world’s software. It remains the lingua franca of the computer universe, as it was in the 1980s and 1990s, and will continue to be so even in the future when it comes to high performance and interfacing with hardware.

An extensive revision has been carried out in this book to make it compatible with the latest revisions to C Standards. In addition, the second edition also covers the significant differences between C90, C99 and C11, including all the language features and library functions added in C99 and C11. In Annexure 3, is given a brief account of the revisions made to the Standard on C language in the years 1999 and 2011. Multithreading is one of the major features that has been added in C11. Chapter 19 on Multithreading gives a comprehensive guidance to use this feature. A separate chapter on Strings has been carved out in order to give it the due importance. The chapters on Arrays, Functions, Pointers, Recursion have all been further strengthened. I’ve also taken the opportunity to improve the wording and explanations throughout the book. The changes are extensive and painstaking: every sentence has been checked and, if necessary, rewritten. Although much has changed in this edition, I’ve tried to retain the original chapter and section numbering as much as possible. Certain chapters (the last one) are entirely new, but many chapters have additional sections.

I’ve taken great pains to ensure accuracy in this book. However, in case you spot any error, please e-mail me at subburaj.spr@gmail.com. I would also appreciate hearing about which features you found especially helpful, which ones you could do without, and what you would like to see added.

At this juncture I’d like to thank my editors at Vikas Publishing House and the entire team who got the second edition underway with brisk efficiency to bring it to completion.

As a teacher in the second innings of my career, I wish the students of all streams to read every word in this book with attention to become expert C programmers and to achieve success in their career.

## Preface to the First Edition

The new millennium will be of many challenges and opportunities. While we ready ourselves to face these new opportunities and challenges, it is appropriate that we pause for a while and take stock of the milestones that we have crossed and the manner in which computerisation has taken shape. This would set the tone and pace for the journey ahead.

The computing movement began in a small way, thanks to academia and research scholars. Subsequently, this effort was supplemented and initiated in a number of organisations in the early eighties. Then this movement was placed in a broader canvas, thanks to the availability of personal computers and programming environments at lower costs.

Today, computers are influencing every sphere of human activity. There is hardly any field left into which computers have not made inroads. Now, only human creativity and imagination confine the avenues of computer applications.

Learning computers has become a virtual necessity. The aim of this book is to make the user learn effectively the “C” programming language, which is one of the core elements of computer education.

“C” is traditionally the language for system programming. It has spawned a number of innovations in the area of software and Information Technology. In fact, it is the forerunner to a new programming paradigm namely object oriented technology(OOT). The major contribution of OOT is the emergence of graphical user interface leading to tremendous use of computers. Learning “C” will be continued to be sought after, for many years to come. The book has been designed to facilitate a step by step learning process with one step at a time, so as to absorb easily, the concepts of this important computer language.

I would like to acknowledge both direct and indirect contributions made by numerous individuals (my colleagues, students and friends) and organisations, which led to the successful completion of this book.

The views/opinions expressed in this book are that of the author in his personal capacity and not of Government of India/Ministry of Information Technology/ETDC, Chennai.

The various brand names, trademarks and service marks are the property of their respective owners.

I will appreciate feedback and suggestions from users for improving the book in its next edition.

Dr R Subburaj

## Contents

- Preface to Second Edition vii
- Preface to First Edition viii

## 1. Algorithms for Problem Solving Using Computers 1 – 25

- Introduction 2
- Basic Model of Computation 2
- Defining the Problem 3
- Use of Examples for Problem Solving 4
- Divide and Conquer 5
- Designing a Solution to the Problem Using Computers 5
- Algorithms for Solving Problems 5
- Flowchart 6
- Control Structures 7
- Pseudo-code 10
- Testing the Algorithm 11
- Flowchart vs. Pseudo-code 11
- Program Design and Implementation Issues 12
- Top Down and Bottom Up Designs 12
- Data Organization and Data Structures 12
- Construction of Loops 13
- Initial Conditions 13
- Terminating Condition 13
- Writing the Program 14
- Modular Design 14
- Choice of Variable Names 14
- Documentation of Programs 14
- Testing the Program 15
- Sample Algorithms 15
- Exchanging Values of Two Variables 15
- Decimal Base to Binary Base Conversion 16
- Reversing Digits of an Integer 18
- Greatest Common Divisor (GCD) 19
- Prime Numbers 20
