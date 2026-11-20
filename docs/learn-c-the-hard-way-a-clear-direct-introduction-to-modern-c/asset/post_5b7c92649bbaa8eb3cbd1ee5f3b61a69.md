
## Learn C the HARD WAY

Practical Exercises on the Computational Subjects You Keep Avoiding (Like C)

ZED A. SHAW

## LEARN C THE HARD WAY

## Zed Shaw's Hard Way Series

![](img/e8d95f51f4685325f1c69c5427e60662_2_0.png)

![](img/e8d95f51f4685325f1c69c5427e60662_2_1.png)

Visit informit.com/hardway for a complete list of available publications.

Zed Shaw's Hard Way Series emphasizes instruction and making things as the best way to get started in many computer science topics. Each book in the series is designed around short, understandable exercises that take you through a course of instruction that creates working software. All exercises are thoroughly tested to verify they work with real students, thus increasing your chance of success. The accompanying video walks you through the code in each exercise. Zed adds a bit of humor and inside jokes to make you laugh while you're learning.

![](img/e8d95f51f4685325f1c69c5427e60662_2_2.png)

Make sure to connect with us! informit.com/socialconnect

![](img/e8d95f51f4685325f1c69c5427e60662_2_3.png)

## LEARN C THE HARD WAY

Practical Exercises on the Computational Subjects You Keep Avoiding (Like C)

Zed A. Shaw

Addison-Wesley

- New York • Boston • Indianapolis • San Francisco
- Toronto • Montreal • London • Munich • Paris • Madrid
- Capetown • Sydney • Tokyo • Singapore • Mexico City

Many of the designations used by manufacturers and sellers to distinguish their products are claimed as trademarks. Where those designations appear in this book, and the publisher was aware of a trademark claim, the designations have been printed with initial capital letters or in all capitals.

The author and publisher have taken care in the preparation of this book, but make no expressed or implied warranty of any kind and assume no responsibility for errors or omissions. No liability is assumed for incidental or consequential damages in connection with or arising out of the use of the information or programs contained herein.

For information about buying this title in bulk quantities, or for special sales opportunities (which may include electronic versions; custom cover designs; and content particular to your business, training goals, marketing focus, or branding interests), please contact our corporate sales department at corpsales@pearsoned.com or (800) 382-3419.

For government sales inquiries, please contact governmentsales@pearsoned.com.

For questions about sales outside the U.S., please contact international@pearsoned.com.

Visit us on the Web: informit.com/law

## Library of Congress Cataloging-in-Publication Data

Shaw, Zed, author. Learn C the hard way : practical exercises on the computational subjects you keep avoiding (like C) / Zed A. Shaw. -- First edition. pages cm. Includes index. ISBN 978-0-321-88492-3 (pbk. : alk. paper)--ISBN 0-321-88492-2 (pbk. : alk. paper) 1. C (Computer program language)--Problems, exercises, etc. I. Title. QA76.73.C155473 2016 005.13'--dc23 2015020858

## Copyright © 2016 Zed A. Shaw

All rights reserved. Printed in the United States of America. This publication is protected by copyright, and permission must be obtained from the publisher prior to any prohibited reproduction, storage in a retrieval system, or transmission in any form or by any means, electronic, mechanical, photocopying, recording, or likewise. To obtain permission to use material from this work, please submit a written request to Pearson Education, Inc., Permissions Department, 200 Old Tappan Road, Old Tappan, New Jersey 07675, or you may fax your request to (201) 236-3290.

ISBN-13: 978-0-321-88492-3 ISBN-10: 0-321-88492-2

Text printed in the United States on recycled paper at RR Donnelley in Crawfordsville, Indiana. First printing, August 2015

## Contents

- Acknowledgments . . . . . . . . . . . . . . . . . . . . xiv
- This Book Is Not Really about C . . . . . . . . . . . . . xv
- The Undefined Behaviorists . . . . . . . . . . . . . . . . xvi
- C Is a Pretty and Ugly Language . . . . . . . . . . . . . xvii
- What You Will Learn . . . . . . . . . . . . . . . . . . . xviii
- How to Read This Book . . . . . . . . . . . . . . . . . . xviii
- The Videos . . . . . . . . . . . . . . . . . . . . . . . xii
- The Core Competencies . . . . . . . . . . . . . . . . . . xix
- Reading and Writing . . . . . . . . . . . . . . . . . . . xix
- Attention to Detail . . . . . . . . . . . . . . . . . . . xx
- Spotting Differences . . . . . . . . . . . . . . . . . . . xx
- Planning and Debugging . . . . . . . . . . . . . . . . . . xx
- Exercise 0 The Setup . . . . . . . . . . . . . . . . . . . 2
  - Linux . . . . . . . . . . . . . . . . . . . . . . . . . . . 2
  - Mac OS X . . . . . . . . . . . . . . . . . . . . . . . . . 2
  - Windows . . . . . . . . . . . . . . . . . . . . . . . . . . 3
  - Text Editor . . . . . . . . . . . . . . . . . . . . . . . . 3
  - Do Not Use an IDE . . . . . . . . . . . . . . . . . . . . . 4
- Exercise 1 Dust Off That Compiler . . . . . . . . . . . . . 6
  - Breaking It Down . . . . . . . . . . . . . . . . . . . . . 6
  - What You Should See . . . . . . . . . . . . . . . . . . . 7
  - How to Break It . . . . . . . . . . . . . . . . . . . . . . 8
  - Extra Credit . . . . . . . . . . . . . . . . . . . . . . . . 8
- Exercise 2 Using Makefiles to Build . . . . . . . . . . . . 10
  - Using Make . . . . . . . . . . . . . . . . . . . . . . . . 10
  - What You Should See . . . . . . . . . . . . . . . . . . . 11
  - How to Break It . . . . . . . . . . . . . . . . . . . . . . 12
  - Extra Credit . . . . . . . . . . . . . . . . . . . . . . . . 12
- Exercise 3 Formatted Printing . . . . . . . . . . . . . . . 14
  - What You Should See . . . . . . . . . . . . . . . . . . . 15
  - External Research . . . . . . . . . . . . . . . . . . . . . 15
  - How to Break It . . . . . . . . . . . . . . . 15
  - Extra Credit . . . . . . . . . . . . . . . . . . 16
- Exercise 4 Using a Debugger . . . . . . . . . . . 18
  - GDB Tricks . . . . . . . . . . . . . . . . . . . 18
  - GDB Quick Reference . . . . . . . . . . . . . . . 18
  - LLDB Quick Reference . . . . . . . . . . . . . . . 19
- Exercise 5 Memorizing C Operators . . . . . . . . . 20
  - How to Memorize . . . . . . . . . . . . . . . . . 20
  - The List of Operators . . . . . . . . . . . . . . . 21
- Exercise 6 Memorizing C Syntax . . . . . . . . . . 26
  - The Keywords . . . . . . . . . . . . . . . . . . 26
  - Syntax Structures . . . . . . . . . . . . . . . . 27
  - A Word of Encouragement . . . . . . . . . . . . . 30
  - A Word of Warning . . . . . . . . . . . . . . . . 31
- Exercise 7 Variables and Types . . . . . . . . . . 32
  - What You Should See . . . . . . . . . . . . . . . 34
  - How to Break It . . . . . . . . . . . . . . . . . 34
  - Extra Credit . . . . . . . . . . . . . . . . . . 34
- Exercise 8 If Else-If Else . . . . . . . . . . . . 36
  - What You Should See . . . . . . . . . . . . . . . 36
  - How to Break It . . . . . . . . . . . . . . . . . 37
  - Extra Credit . . . . . . . . . . . . . . . . . . 38
- Exercise 9 While-Loop and Boolean Expressions . . . 40
  - What You Should See . . . . . . . . . . . . . . . 40
  - How to Break It . . . . . . . . . . . . . . . . . 41
  - Extra Credit . . . . . . . . . . . . . . . . . . 41
- Exercise 10 Switch Statements . . . . . . . . . . 42
  - What You Should See . . . . . . . . . . . . . . . 43
  - How to Break It . . . . . . . . . . . . . . . . . 44
  - Extra Credit . . . . . . . . . . . . . . . . . . 44
- Exercise 11 Arrays and Strings . . . . . . . . . . 46
  - What You Should See . . . . . . . . . . . . . . . 47
  - How to Break It . . . . . . . . . . . . . . . . . 48
  - Extra Credit . . . . . . . . . . . . . . . . . . 48
- Exercise 12 Sizes and Arrays . . . . . . . . . . . 50
  - What You Should See . . . . . . . . . . . . . . . 51
