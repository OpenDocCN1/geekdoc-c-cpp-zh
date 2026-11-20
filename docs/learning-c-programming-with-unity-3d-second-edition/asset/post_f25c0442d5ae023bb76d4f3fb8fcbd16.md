
![](img/c2d973d966e3bd0374c67db0671bafd0_0_0.png)

## Learning C# Programming with Unity 3D

SECOND EDITION

Alex Okita

## Learning C# Programming with Unity 3D

## Taylor & Francis
Taylor & Francis Group
http://taylorandfrancis.com

## Learning C# Programming with Unity 3D

## Second Edition

Alex Okita

CRC Press Taylor & Francis Group Boca Raton London New York CRC Press is an imprint of Taylor & Francis Group, an informa business AN A K PETERS BOOK

CRC Press
Taylor & Francis Group
6000 Broken Sound Parkway NW, Suite 300
Boca Raton, FL 33487-2742

© 2020 by Taylor & Francis Group, LLC
CRC Press is an imprint of Taylor & Francis Group, an Informa business

No claim to original U.S. Government works

Printed on acid-free paper

International Standard Book Number-13: 978-1-138-33681-0 (paperback)
978-1-138-33682-7 (hardback)

This book contains information obtained from authentic and highly regarded sources. Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have not attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.

Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.

For permission to photocopy or use material electronically from this work, please access www.copyright.com (http://www.copyright.com/) or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400. CCC is a not-for-profit organization that provides licenses and registration for a variety of users. For organizations that have been granted a photocopy license by the CCC, a separate system of payment has been arranged.

Trademark Notice: Product or corporate names may be trademarks or registered trademarks, and are used only for identification and explanation without intent to infringe.

## Library of Congress Cataloging-in-Publication Data

Names: Okita, Alex, author.
Title: Learning C# programming with Unity 3D / Alex Okita.
Description: Second edition. | Boca Raton, FL : CRC Press/Taylor & Francis Group, 2019.
Identifiers: LCCN 2019010200 | ISBN 9781138336810 (pbk : acid-free paper) | ISBN 9781138336827 (hardback) : acid-free paper
Subjects: C# (Computer program language) | Unity (Electronic game engine) | Three-dimensional display systems.
Classification: LCC QA76.76.C673 O43 2019 | DDC 794.8/1526--dc23
LC record available at https://lccn.loc.gov/2019010200

Visit the Taylor & Francis Web site at
http://www.taylorandfrancis.com
and the CRC Press Web site at
http://www.crcpress.com

## Contents

- 1. Introduction: What This Book Is About. ........................ 1
  - 1.1 Why Read a Book: Why This Book May or May Not Be for You ........................ 1
    - 1.1.1 Do I Need to Know Math? .................................................................... 2
    - 1.1.2 Programming as a Form of Expression ................................................... 2
    - 1.1.3 Games as a Stage with Lights ............................................................... 2
  - 1.2 Personal Information ........................................................................ 2
  - 1.3 A Brief History of Computer Programming: How Programming Came to Be ..... 3
    - 1.3.1 Mechanical Computers ........................................................................ 3
    - 1.3.2 Logic ................................................................................................ 3
    - 1.3.3 Computer Science ................................................................................ 3
    - 1.3.4 The Origin of Software ........................................................................ 4
    - 1.3.5 Modern Computer Language .................................................................. 4
    - 1.3.6 The Future of Computer Languages ...................................................... 4
  - 1.4 C#: A Flexible Programming Language .................................................... 4
    - 1.4.1 C# Paradigm ...................................................................................... 5
    - 1.4.2 Unity 3D: A Brief History of Game Engines ........................................ 5
    - 1.4.3 Why Use Unity 3D to Learn? ................................................................ 6
    - 1.4.4 How Does Unity 3D Use C#? ................................................................ 6
      - 1.4.4.1 How to Tell Unity 3D What to Do .................................................... 7
  - 1.5 What Is Programming? ............................................................................ 7
    - 1.5.1 What Does C# Look Like? .................................................................... 8
    - 1.5.2 Learning to Copy and Paste .................................................................. 9
    - 1.5.3 Iteration ............................................................................................ 9
  - 1.6 Compiling: Turning Words into Computer Instruction .............................. 9
  - 1.7 What We've Learned .............................................................................. 10
  - 1.8 Leveling Up: The Path Ahead .................................................................. 10

- 2. Before You Begin .................................................................................... 11
  - 2.1 What Will Be Covered in This Chapter .................................................... 11
  - 2.2 Unity 3D Installation ............................................................................. 13
    - 2.2.1 Visual Studio Installation ................................................................... 15
    - 2.2.2 Unity Version Numbering ................................................................... 16
  - 2.3 Git SCM Installation .............................................................................. 17
    - 2.3.1 Git-SCM.com Git Software (Optional) ................................................. 17
    - 2.3.2 GitHub.com Sign Up! (Also Optional) ................................................. 18
    - 2.3.3 Git: The Basics ................................................................................... 20
    - 2.3.4 Your First Repo ................................................................................... 22
    - 2.3.5 Before Moving On ................................................................................ 25
  - 2.4 Unity General Overview .......................................................................... 26
    - 2.4.1 The Main Window ................................................................................. 27
      - 2.4.1.1 Toolbar ............................................................................................ 27
      - 2.4.1.2 Scene, Game View, and Asset Store ................................................. 28
      - 2.4.1.3 Hierarchy Panel ................................................................................ 28
      - 2.4.1.4 Inspector Panel ........................ 29
      - 2.4.1.5 Project and Console Panel ............ 29
      - 2.4.1.6 Assets Directory ..................... 31
      - 2.4.1.7 Project Settings Directory ........... 32
      - 2.4.1.8 Packages Directory ................... 32
    - 2.4.2 Git Ignore ............................. 32
    - 2.4.3 What We've Learned ..................... 32
  - **2.5 Sample Code ............................. 33**
    - 2.5.1 Code Fragments ........................ 33
    - 2.5.2 Are Errors Bad? ...................... 34
      - 2.5.2.1 Compile-Time and Run-Time Errors ... 34
    - 2.5.3 How to Follow Along .................. 35
    - 2.5.4 Comments: A First Look ............... 36
    - 2.5.5 What We've Learned ................... 37
  - **2.6 Working with C# Game Engines ........... 37**
    - 2.6.1 Creating and Assigning a New C# File: Now It's Your Turn ... 40
    - 2.6.2 Naming Your New File ................. 42
    - 2.6.3 Using Your New File .................. 43
    - 2.6.4 Additional Unity 3D Tools ............ 48
    - 2.6.5 Working in a Live Scene .............. 50
    - 2.6.6 Saving a Scene ....................... 50
    - 2.6.7 Opening a Scene ...................... 50
    - 2.6.8 What We've Learned ................... 51
  - **2.7 Leveling Up: The Journey Has Just Begun ... 51**

- **3. First Steps: Just Getting Started ......... 53**
  - 3.1 What Will Be Covered in This Chapter ... 53
  - 3.2 Review ................................. 54
    - 3.2.1 Submitting Changes to Git ............ 54
  - **3.3 Let's Build a Game—Part 1 ................ 56**
    - 3.3.1 Movement Experiments ................. 57
    - 3.3.2 Reading Programmer Documentation ..... 58
  - **3.4 Tokens ................................... 61**
    - 3.4.1 Writing C# ........................... 62
    - 3.4.2 Comments: A First Look ............... 63
    - 3.4.3 Separator Tokens ..................... 64
    - 3.4.4 Operator Tokens ...................... 65
    - 3.4.5 Literals ............................. 66
    - 3.4.6 Transitive and Non-Transitive Operations ... 67
    - 3.4.7 Putting It All Together .............. 67
    - 3.4.8 What We've Learned ................... 69
  - **3.5 Statements and Expressions ............... 69**
    - 3.5.1 Expressions .......................... 70
    - 3.5.2 How Unity 3D Executes Your Code ...... 70
    - 3.5.3 Thinking in Algorithms ............... 70
      - 3.5.3.1 Wash, Rinse, Repeat ................ 73
    - 3.5.4 What We've Learned ................... 73
  - **3.6 Keywords ................................. 73**
    - 3.6.1 The Class Keyword .................... 74
    - 3.6.2 What We've Learned ................... 76
  - **3.7 White Space .............................. 76**
    - 3.7.1 Code Style ........................... 78
    - 3.7.2 What We've Learned ................... 79

