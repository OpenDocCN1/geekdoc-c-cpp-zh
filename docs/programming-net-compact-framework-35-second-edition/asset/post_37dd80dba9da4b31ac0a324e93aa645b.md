
## Programming .NET Compact Framework 3.5

> If you're interested in developing for this burgeoning platform, there is no one better able to get you up-to-speed.
> -From the Foreword by Rob Tiffany, mobility architect, Microsoft

Second Edition

![](img/2f1aa64dd495785f02701c4a6de4cd61_0_0.png)

Paul Yao
David Durant

## Praise for Programming .NET Compact Framework 3.5, Second Edition

“Each day it seems that mobile devices are becoming more common and critical to our everyday lives. As more developers target this growing market, the need for a trusted guide grows, and this book provides that guidance. The authors have reached a rare balance in which they provide the core knowledge required to start the journey of mobile development as well as the depth to support a seasoned developer. Every developer building applications for Windows Mobile devices should have this book close at hand to guide them through the challenges and rewards of creating their applications.”

—Mike Erickson, principal consultant, Neudesic

“This is one of the most complete technical books available on deploying smart-device applications with Visual Studio and the Compact Framework 3.5. It covers many necessary topics, from preserving battery life to communicating with the outside world using WCF and everything in between. Whether you have been developing in the Compact Framework for years or are just getting started, this book has something in it for you.”

—Jason Estes, senior software engineer, Itron

“This book arms Windows Mobile developers with the core knowledge they need for building rich business and personal applications. It also gives them great insight into what is going on under the covers, how the platform is unique compared to other versions of Windows, and how to build robust Windows Mobile applications productively.”

—Brian Noyes, chief architect, IDesign, Inc.

“This is the best resource I’ve ever seen for programming the Compact Framework. This book should be on the desk of everybody doing mobile development.”

—Rebecca M. Riordan, author of Seeing Data

“With valuable information added to this new edition, Paul Yao and David Durant have enhanced their already invaluable guide to programming for the .NET Compact Framework. If you’re a serious mobile programmer, this is the one book you need on your shelf—but it won’t stay there.”

—Josh Trupin, Microsoft Corporation

“Yao and Durant’s second edition of their popular .NET CF book is a much-needed update for all developers who want to build apps for the Windows Marketplace for Mobile. The book provides comprehensive coverage of the technology, and it is well suited for both .NET CF beginners and experts.”

—Michael Yuan, cofounder, Ringful LLC

This page intentionally left blank

## Programming .NET Compact Framework 3.5

Second Edition

![](img/2f1aa64dd495785f02701c4a6de4cd61_4_0.png)

Visit informit.com/msdotnetseries for a complete list of available products.

The award-winning Microsoft .NET Development Series was established in 2002 to provide professional developers with the most comprehensive, practical coverage of the latest .NET technologies. Authors in this series include Microsoft architects, MVPs, and other experts and leaders in the field of Microsoft development technologies. Each book provides developers with the vital information and critical insight they need to write highly effective applications.

## Programming .NET Compact Framework 3.5

Second Edition

Paul Yao
David Durant

Addison-Wesley
Upper Saddle River, NJ • Boston • Indianapolis • San Francisco
New York • Toronto • Montreal • London • Munich • Paris • Madrid
Cape Town • Sydney • Tokyo • Singapore • Mexico City

Many of the designations used by manufacturers and sellers to distinguish their products are claimed as trademarks. Where those designations appear in this book, and the publisher was aware of a trademark claim, the designations have been printed with initial capital letters or in all capitals.

The .NET logo is either a registered trademark or trademark of Microsoft Corporation in the United States and/or other countries and is used under license from Microsoft.

Microsoft, Windows, Visual Basic, Visual C#, and Visual C++ are either registered trademarks or trademarks of Microsoft Corporation in the United States and/or other countries/regions.

The author and publisher have taken care in the preparation of this book, but make no expressed or implied warranty of any kind and assume no responsibility for errors or omissions. No liability is assumed for incidental or consequential damages in connection with or arising out of the use of the information or programs contained herein.

The publisher offers excellent discounts on this book when ordered in quantity for bulk purchases or special sales, which may include electronic versions and/or custom covers and content particular to your business, academic goals, marketing focus, and branding interests. For more information, please contact:

U.S. Corporate and Government Sales
(800) 382-3419
corpsales@pearsontechgroup.com

For sales outside the United States please contact:

International Sales
international@pearson.com

Visit us on the Web: informit.com/aw

## Library of Congress Cataloging-in-Publication Data

Yao, Paul.
Programming .NET Compact Framework 3.5 / Paul Yao, David Durant. — 2nd ed.
p. cm.
Rev. ed. of: .NET Compact Framework programming with C#. 2004.
Includes index.
ISBN 0-321-54758-2 (pbk. : alk. paper)
1. C# (Computer program language) 2. Microsoft .NET Framework. 1. Durant, David. II. Yao, Paul. .NET Compact Framework programming with C#. III. Title.
QA76.73.C154Y36 2009
006.78'25—dc22

2009022724

Copyright © 2010 Pearson Education, Inc.

All rights reserved. Printed in the United States of America. This publication is protected by copyright, and permission must be obtained from the publisher prior to any prohibited reproduction, storage in a retrieval system, or transmission in any form or by any means, electronic, mechanical, photocopying, recording, or likewise. For information regarding permissions, write to:

Pearson Education, Inc.
Rights and Contracts Department
501 Boylston Street, Suite 900
Boston, MA 02116
Fax (617) 671-3447

ISBN-13: 978-0-321-54758-2

ISBN-10: 0-321-54758-7

Text printed in the United States on recycled paper at Edwards Brothers, in Ann Arbor, Michigan.

First printing, September 2009

For my son, Jasper Harold Yao.
—Paul

To my wife, Betty, for her love and support during the writing of this book.
—Dave

![](img/2f1aa64dd495785f02701c4a6de4cd61_7_0.png)

This page intentionally left blank

## Contents

- Figures xxvii
- Tables xxi
- Foreword xxv
- Preface xxvii
- Acknowledgements xxxiii
- About the Authors xxxvii

## 1 Mobile Phone Programming 1

### 1.1 Selecting an Application Programming Interface 4

- 1.1.1 The Win32 API 8
- 1.1.2 The .NET Compact Framework 14
- 1.1.3 The Web Browser 17
- 1.1.4 Rich Internet Applications (RIAs) 18

### 1.2 Memory Management 19

- 1.2.1 Metadata Maps 19
- 1.2.2 The JITted Code Pool 20
- 1.2.3 Garbage Collector Pools 22
- 1.2.4 Garbage Collection and Data 23
- 1.2.5 Automatic Garbage Collection 25
- 1.2.6 Special Handling of Managed Data 27
- 1.2.7 Manual Memory Management of Native Data 36

### 1.3 Conclusion 37

## 2 Extending Battery Life 39

### 2.1 What Is the Problem? 40

- 2.1.1 Basic Questions to Ask 41
- 2.1.2 Factors Influencing Battery Life 41

### 2.2 Measuring Battery Usage 43

- 2.2.1 Talk Time and Standby Time 44
- 2.2.2 Power Measurement Method 1: Software-Only Approach 45
- 2.2.3 Power Measurement Method 2: Dedicated Hardware 48

### 2.3 Device Power Study 51

- 2.3.1 Standby Power Usage 53
- 2.3.2 Backlight Power Usage 54
- 2.3.3 Power Usage for Communicating 57
- 2.3.4 Multimedia Power Usage 57

### 2.4 Conclusion 58

## 3 Platform Invoke 59

### 3.1 Overview of P/Invoke 60

- 3.1.1 When to Use P/Invoke 61
- 3.1.2 Why We Prefer .NET Compact Framework Classes over Win32 Functions 63
- 3.1.3 Porting Native Code to Managed Code 64
- 3.1.4 Creating Component Object Model (COM) Support 65

### 3.2 Creating P/Invoke Declarations 66

- 3.2.1 A Simple Function: MessageBox 66
- 3.2.2 Native Function Details 68
- 3.2.3 Function Return Values 72
- 3.2.4 Getting Started: C-Style Function Declarations 72

### 3.3 Supported P/Invoke Function Parameters 75

- 3.3.1 The Limits of Parameter Passing 76
- 3.3.2 Simple Data Types 76
- 3.3.3 Passing Parameters by Value versus by Reference 79
- 3.3.4 Passing String Parameters by Value 82
- 3.3.5 Structures 82
- 3.3.6 Type of Types versus Type of Parameters 88
- 3.3.7 Arrays 90

### 3.4 A Sample Program: CallWin32 93

### 3.5 Writing Win32 Dynamic Link Libraries 96

- 3.5.1 Declaring C++ Functions in a DLL. 97
