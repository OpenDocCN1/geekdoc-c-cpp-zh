
## Web Technologies
A COMPUTER SCIENCE PERSPECTIVE

![](img/c6d57da9075e1512a2e36abf96b9b0f2_0_0.png)

JEFFREY C. JACKSON

## WEB TECHNOLOGIES
### A Computer Science Perspective

Jeffrey C. Jackson

*Duquesne University*

![](img/c6d57da9075e1512a2e36abf96b9b0f2_1_0.png)

Upper Saddle River, New Jersey 07458

## Library of Congress Cataloging-in-Publication Data

Jackson, Jeffrey C.

Web technologies : a computer science perspective / Jeffrey C. Jackson.

p. cm.

Includes bibliographical references and index.

ISBN 0-13-185603-0

1. Web services. 2. World wide web. 3. Internet programming. I. Title.

TK5105.88813.333 2006

006.76--dc22

2006019529

Vice President and Editorial Director,
ECS: Marcia J. Horton
Executive Editor: Tracy Dunkelberger
Associate Editor: Carole Snyder
Editorial Assistant: Christianna Lee
Executive Managing Editor: Vince O'Brien
Managing Editor: Camille Trentacoste
Production Editor: Shelley C. Leager
Director of Creative Services: Paul Belfanti

Creative Director: Juan Lopez
Art Director and Cover Manager: Jayne Conte
Managing Editor, AV Management and Production: Patricia Burns
Art Editor: Gregory Dulles
Manufacturing Manager, ESM: Alexis Heydt-Long
Manufacturing Buyer: Lisa McDowell
Executive Marketing Manager: Robin O'Brien
Marketing Assistant: Mack Patterson

![](img/c6d57da9075e1512a2e36abf96b9b0f2_2_0.png)

© 2007 Pearson Education, Inc.
Pearson Prentice Hall
Pearson Education, Inc., Upper Saddle River, NJ 07458

All rights reserved. No part of this book may be reproduced in any form or by any means, without permission in writing from the publisher.

Pearson Prentice Hall™ is a trademark of Pearson Education, Inc.

All other trademarks or product names are the property of their respective owners.

The author and publisher of this book have used their best efforts in preparing this book. These efforts include the development, research, and testing of the theories and programs to determine their effectiveness. The author and publisher make no warranty of any kind, expressed or implied, with regard to these programs or the documentation contained in this book. The author and publisher shall not be liable in any event for incidental or consequential damages in connection with, or arising out of, the furnishing, performance, or use of these programs.

Printed in the United States of America
10 9 8 7 6 5 4 3 2 1
ISBN 0-13-185603-0

- Pearson Education Ltd., London
- Pearson Education Australia Pty, Ltd., Sydney
- Pearson Education Singapore, Pte. Ltd.
- Pearson Education North Asia Ltd., Hong Kong
- Pearson Education Canada, Inc., Toronto
- Pearson Educación de Mexico, S.A. de C.V.
- Pearson Education—Japan, Tokyo
- Pearson Education Malaysia, Pte. Ltd.
- Pearson Education, Inc., Upper Saddle River, New Jersey

## Contents

- **Preface**
- Purpose and Scope . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . xii
- Features . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . xii
- Textbook Plan and Course Sequences . . . . . . . . . . . . . . . . . . . . xiii
- Source Files . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . xiv
- Acknowledgments . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . xiv

## CHAPTER 1 Web Essentials: Clients, Servers, and Communication . . . . . . . . . . . . . . 1

### 1.1 The Internet . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 1
### 1.2 Basic Internet Protocols . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
### 1.2.1 TCP/IP . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 4
### 1.2.2 UDP, DNS, and Domain Names . . . . . . . . . . . . . . . . . . . . . . . 7
### 1.2.3 Higher-Level Protocols . . . . . . . . . . . . . . . . . . . . . . . . . . 8
### 1.3 The World Wide Web . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 9
### 1.3.1 Hypertext Transport Protocol . . . . . . . . . . . . . . . . . . . . . . 10
### 1.4 HTTP Request Message . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
### 1.4.1 Overall Structure . . . . . . . . . . . . . . . . . . . . . . . . . . . . 12
### 1.4.2 HTTP Version . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
### 1.4.3 Request-URI . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 13
### 1.4.4 Request Method . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 14
### 1.4.5 Header Fields and MIME Types . . . . . . . . . . . . . . . . . . . . . 15
### 1.5 HTTP Response Message . . . . . . . . . . . . . . . . . . . . . . . . . . . . 17
### 1.5.1 Response Status Line . . . . . . . . . . . . . . . . . . . . . . . . . . 17
### 1.5.2 Response Header Fields . . . . . . . . . . . . . . . . . . . . . . . . . 19
### 1.5.3 Cache Control . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 20
### 1.5.4 Character Sets . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 21
### 1.6 Web Clients . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 23
### 1.6.1 Basic Browser Functions . . . . . . . . . . . . . . . . . . . . . . . . 24
### 1.6.2 URLs . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 25
### 1.6.3 User-Controllable Features . . . . . . . . . . . . . . . . . . . . . . . 27
### 1.6.4 Additional Functionality . . . . . . . . . . . . . . . . . . . . . . . . 29
### 1.7 Web Servers . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 30
### 1.7.1 Server Features . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 30
### 1.7.2 Server History . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 31
### 1.7.3 Server Configuration and Tuning . . . . . . . . . . . . . . . . . . . . 32
### 1.7.4 Defining Virtual Hosts . . . . . . . . . . . . . . . . . . . . . . . . . 36
### 1.7.5 Logging . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 39
### 1.7.6 Access Control . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 42
### 1.7.7 Secure Servers . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 44
### 1.8 Case Study . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 46
### 1.9 References . . . . . . . . . . . . . . . . . . . . . . . . 47

- Exercises . . . . . . . . . . . . . . . . . . . . . . . . . 49

## CHAPTER 2 Markup Languages: XHTML 1.0 . . . . . . . . . . 56

### 2.1 An Introduction to HTML . . . . . . . . . . . . . . . . . 56
### 2.2 HTML's History and Versions . . . . . . . . . . . . . . 59
### 2.2.1 The "War" Years . . . . . . . . . . . . . . . . . . . 59
### 2.2.2 The Clean-up Effort . . . . . . . . . . . . . . . . . 61
### 2.3 Basic XHTML Syntax and Semantics . . . . . . . . . . . 64
### 2.3.1 Document Type Declaration . . . . . . . . . . . . . . 64
### 2.3.2 White Space in Character Data . . . . . . . . . . . . 65
### 2.3.3 Unrecognized Elements and Attributes . . . . . . . . . 67
### 2.3.4 Special Characters . . . . . . . . . . . . . . . . . . 68
### 2.3.5 Attributes . . . . . . . . . . . . . . . . . . . . . . 70
### 2.4 Some Fundamental HTML Elements . . . . . . . . . . . . . 72
### 2.4.1 Headings: h1 and Friends . . . . . . . . . . . . . . . 72
### 2.4.2 Spacing: pre and br . . . . . . . . . . . . . . . . . 73
### 2.4.3 Formatting Text Phrases: span, strong, tt, etc. . . . . 75
### 2.4.4 Horizontal Rule: hr . . . . . . . . . . . . . . . . . 76
### 2.4.5 Images: The img Element . . . . . . . . . . . . . . . 76
### 2.4.6 Links: The a Element . . . . . . . . . . . . . . . . . 78
### 2.4.7 Comments . . . . . . . . . . . . . . . . . . . . . . . 79
### 2.4.8 Nesting Elements . . . . . . . . . . . . . . . . . . . 80
### 2.5 Relative URLs . . . . . . . . . . . . . . . . . . . . . . 81
### 2.6 Lists . . . . . . . . . . . . . . . . . . . . . . . . . . 83
### 2.7 Tables . . . . . . . . . . . . . . . . . . . . . . . . . . 85
### 2.8 Frames . . . . . . . . . . . . . . . . . . . . . . . . . . 89
### 2.9 Forms . . . . . . . . . . . . . . . . . . . . . . . . . . 91
### 2.10 Defining XHTML's Abstract Syntax: XML . . . . . . . . . 98
### 2.10.1 Element Type Declarations . . . . . . . . . . . . . . 99
### 2.10.2 Attribute List Declarations . . . . . . . . . . . . . 101
### 2.10.3 Entity Declarations . . . . . . . . . . . . . . . . . 104
### 2.10.4 DTD Files . . . . . . . . . . . . . . . . . . . . . . 105
### 2.11 Creating HTML Documents . . . . . . . . . . . . . . . . 106
### 2.12 Case Study . . . . . . . . . . . . . . . . . . . . . . . 107
### 2.13 References . . . . . . . . . . . . . . . . . . . . . . . 112

- Exercises . . . . . . . . . . . . . . . . . . . . . . . . . . 113

## CHAPTER 3 Style Sheets: CSS . . . . . . . . . . . . . . . . 121

### 3.1 Introduction to Cascading Style Sheets . . . . . . . . . . 121
### 3.2 Cascading Style Sheet Features . . . . . . . . . . . . . . 123
### 3.3 CSS Core Syntax . . . . . . . . . . . . . . . . . . . . . 125
### 3.3.1 Selector Strings . . . . . . . . . . . . . . . . . . . 126
### 3.3.2 At-Rules . . . . . . . . . . . . . . . . . . . . . . . 131
### 3.4 Style Sheets and HTML . . . . . . . . . . . . . . . . . . 132
