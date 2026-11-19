
PRENTICE HALL OPEN SOURCE SOFTWARE DEVELOPMENT SERIES

## An Introduction to Design Patterns in C++ with Qt

Second Edition

![](img/12fdd2321a174fc4308428425c32fe0d_0_0.png)

Alan Ezust • Paul Ezust

Foreword by Lars Knoll, Director Qt Research and Development

www.it-ebooks.info

## An Introduction to Design Patterns in C++ with Qt™, 2nd Edition

## The Prentice Hall Open Source Software Development Series
Arnold Robbins, Series Editor

![](img/12fdd2321a174fc4308428425c32fe0d_2_0.png)

Visit informit.com/opensourcedev for a complete list of available publications.

Open Source technology has revolutionized the computing world. From MySQL to the Python programming language, these technologies are in use on many different systems, ranging from proprietary systems, to Linux systems, to traditional UNIX systems, to mainframes. **The Prentice Hall Open Source Software Development Series** is designed to bring you the best of these Open Source technologies. Not only will you learn how to use them for your projects, but you will learn from them. By seeing real code from real applications, you will learn the best practices of Open Source developers the world over.

## An Introduction to Design Patterns in C++ with Qt™, 2nd Edition

Alan Ezust and Paul Ezust

![](img/12fdd2321a174fc4308428425c32fe0d_3_0.png)

PRENTICE HALL

Upper Saddle River, NJ · Boston · Indianapolis · San Francisco
New York · Toronto · Montreal · London · Munich · Paris · Madrid
Cape Town · Sydney · Tokyo · Singapore · Mexico City

Many of the designations used by manufacturers and sellers to distinguish their products are claimed as trademarks. Where those designations appear in this book, and the publisher was aware of a trademark claim, the designations have been printed with initial capital letters or in all capitals.

The authors and publisher have taken care in the preparation of this book, but make no expressed or implied warranty of any kind and assume no responsibility for errors or omissions. No liability is assumed for incidental or consequential damages in connection with or arising out of the use of the information or programs contained herein.

The publisher offers excellent discounts on this book when ordered in quantity for bulk purchases or special sales, which may include electronic versions and/or custom covers and content particular to your business, training goals, marketing focus, and branding interests. For more information, please contact:

U.S. Corporate and Government Sales
(800) 382-3419
corpsales@pearsontechgroup.com

For sales outside the United States please contact:
International Sales
international@pearson.com
Visit us on the Web: informit.com/ph

Library of Congress Cataloging-in-Publication Data:
Ezust, Alan.
An introduction to design patterns in C++ with Qt / Alan Ezust, Paul Ezust. -- 2nd ed.
p. cm.
Includes bibliographical references and index.
ISBN 978-0-13-282645-7 (hardback : alk. paper)
1. C++ (Computer programming language) 2. Software patterns. 3. Computer software--Reusability. I. Ezust, Paul. II. Title.
QA76.73.C153S94 2011
005.13'3--dc22 201018378

Copyright © 2012 Alan and Paul Ezust

All rights reserved. Printed in the United States of America. This publication is protected by copyright, and permission must be obtained from the publisher prior to any prohibited reproduction, storage in a retrieval system, or transmission in any form or by any means, electronic, mechanical, photocopying, recording, or likewise. For information regarding permissions, write to:

Pearson Education, Inc.
Rights and Contracts Department
501 Boylston Street, Suite 900
Boston, MA 02116
Fax: (617) 671-3447

Tux is created by Larry Ewing, lewing@isc.namu.edu, using GIMP:
Qt and the Qt logo are trademarks of Nokia Corporation and/or its subsidiaries in Finland and other countries.

ISBN-13: 978-0-132-82645-7
ISBN-10: 0-132-82645-3

Text printed in the United States on recycled paper at Courier in Westford, Massachusetts.
First printing September 2011

- Editor-in-Chief: Mark Taub
- Acquisitions Editor: Debbie Williams Cauley
- Managing Editor: Kristy Hart
- Project Editor: Mandie Frank Nicolas-Shirley
- Copy Editor: Ayanna Ayers
- Indexer: Cheryl Lenser
- Proofreader: Gill Editorial Services
- Publishing Coordinator: Kim Boedigheimer
- Cover Designer: Alan Clements
- Composer: Nonie Ratcliff

This book is dedicated to Miriam Ezust, without whom none of our work would have been possible.

This page intentionally left blank

## Contents

- Foreword.................................................................... xv
- Preface....................................................................... xix
- Preface to the Second Edition ........................................... xxii
- Acknowledgments............................................................. xxv
- About the Authors ............................................................ xxx

## Part I: Design Patterns and Qt 4 ............................................ 1

## Chapter 1: C++ Introduction ................................................. 3

- 1.1 Overview of C++............................................................ 3
- 1.2 A Brief History of C++..................................................... 4
- 1.3 C++ First Example.......................................................... 5
- 1.4 Standard Input and Output ............................................... 8
- 1.5 Introduction to Functions ............................................... 11
- 1.6 qmake, Project Files, and makefile .................................... 17
- 1.7 Getting Help Online........................................................ 24
- 1.8 Strings...................................................................... 24
- 1.9 Streams...................................................................... 26
- 1.10 File Streams................................................................ 29
- 1.11 Qt Dialogs for User Input/Output ....................................... 34
- 1.12 Identifiers, Types, and Literals ....................................... 37
- 1.13 C++ Simple Types.......................................................... 40
- 1.14 The Keyword const......................................................... 52
- 1.15 Pointers and Memory Access.............................................. 54
- 1.16 Reference Variables ........................60
- 1.17 const * and * const ........................61
- 1.18 Review Questions............................64

## Chapter 2: Top of the class .....................67

- 2.1 First, There Was struct .....................67
- 2.2 Class Definitions ...........................69
- 2.3 Member Access Specifiers ....................71
- 2.4 Encapsulation ...............................74
- 2.5 Introduction to UML .........................75
- 2.6 Friends of a Class ..........................76
- 2.7 Constructors ................................77
- 2.8 Destructors .................................80
- 2.9 The Keyword static ..........................81
- 2.10 Class Declarations and Definitions .........86
- 2.11 Copy Constructors and Assignment Operators .88
- 2.12 Conversions ................................92
- 2.13 const Member Functions .....................95
- 2.14 Subobjects .................................97
- 2.15 Exercise: Classes ..........................98
- 2.16 Review Questions............................108

## Chapter 3: Introduction to Qt .... 113

- 3.1 Style Guidelines, Naming Conventions ........114
- 3.2 The Qt Core Module ..........................116
- 3.3 qtcreator—An IDE for Qt Programming .........119
- 3.4 Exercises: Introduction to Qt ...............120
- 3.5 Review Questions ............................121

## Chapter 4: Lists .... 122

- 4.1 Introduction to Containers ..................122
- 4.2 Iterators ...................................123
- 4.3 Relationships ...............................129
