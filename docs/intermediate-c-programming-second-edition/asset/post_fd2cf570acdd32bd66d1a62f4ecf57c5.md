
![](img/53ef1200f60fbd6d474acc5e9724d107_0_0.png)

# Intermediate C Programming

# Second Edition

Yung-Hsiang Lu
George K. Thiruvathukal

CRC Press Taylor & Francis Group

## Intermediate C Programming

Revised for a new second edition, Intermediate C Programming provides a stepping-stone for intermediate-level students to go from writing short programs to writing real programs well. It shows students how to identify and eliminate bugs, write clean code, share code with others, and use standard Linux-based tools, such as ddd and valgrind.

This second edition provides expanded coverage of these topics with new material focused on software engineering, including version control and unit testing. The text enhances their programming skills by explaining programming concepts and comparing common mistakes with correct programs. It also discusses how to use debuggers and the strategies for debugging as well as studies the connection between programming and discrete mathematics.

Including additional student and instructor resources available online, this book is particularly appealing as a classroom resource.

Yung-Hsiang Lu is a professor in the School of Electrical and Computer Engineering of Purdue University, West Lafayette, Indiana USA. He is a fellow of the IEEE and distinguished scientist of the ACM. He is the first director of Purdue's John Martinson Entrepreneurial Center. His research areas include computer vision and embedded systems. He received the PhD. from Electrical Engineering of Stanford University, California, USA.

George K. Thiruvathukal is a professor of computer science and the department chairperson at Loyola University Chicago. He is also a visiting computer scientist at Argonne National Laboratory. He is a senior member of the IEEE. His research interests include high-performance computing, distributed systems, software engineering, machine learning, and computer vision. Thiruvathukal received his Ph.D. from the Illinois Institute of Technology.

![](img/53ef1200f60fbd6d474acc5e9724d107_2_0.png)

## Taylor & Francis

Taylor & Francis Group

http://taylorandfrancis.com

# Intermediate C Programming
Second Edition

Yung-Hsiang Lu and George K. Thiruvathukal

CRC Press
Taylor & Francis Group
Boca Raton London New York
CRC Press is an imprint of Taylor & Francis Group, an Informa business

Second edition published 2024
by CRC Press
2885 NW Executive Center Drive, Suite 320, Boca Raton FL 33431
and by CRC Press
4 Park Square, Milton Park, Abingdon, Oxon, OX14 4RN
CRC Press is an imprint of Taylor & Francis Group, LLC
© 2024 Lu Yung-Hsiang and George K. Thiruvathukal
First edition published by CRC Press 2017
Reasonable efforts have been made to publish reliable data and information, but the author and publisher cannot assume responsibility for the validity of all materials or the consequences of their use. The authors and publishers have attempted to trace the copyright holders of all material reproduced in this publication and apologize to copyright holders if permission to publish in this form has not been obtained. If any copyright material has not been acknowledged please write and let us know so we may rectify in any future reprint.
Except as permitted under U.S. Copyright Law, no part of this book may be reprinted, reproduced, transmitted, or utilized in any form by any electronic, mechanical, or other means, now known or hereafter invented, including photocopying, microfilming, and recording, or in any information storage or retrieval system, without written permission from the publishers.
For permission to photocopy or use material electronically from this work, access www.copyright.com or contact the Copyright Clearance Center, Inc. (CCC), 222 Rosewood Drive, Danvers, MA 01923, 978-750-8400. For works that are not available on CCC please contact mkpbookspermissions@tandf.co.uk
Trademark notice: Product or corporate names may be trademarks or registered trademarks and are used only for identification and explanation without intent to infringe.

# Library of Congress Cataloging-in-Publication Data

Names: Lu, Yung-Hsiang (Computer scientist), author. | Thiruvathukal, George K. (George Kuriakose), author.
Title: Intermediate C programming / Lu Yung-Hsiang and George K. Thiruvathukal.
Description: Second edition. | Boca Raton, FL : CRC Press, 2024. | Includes bibliographical references and index. | Summary: “Revised for a new second edition, Intermediate C Programming provides a stepping-stone for intermediate-level students to go from writing short programs to writing real programs well. It shows students how to identify and eliminate bugs, write clean code, share code with others, and use standard Linux-based tools, such as ddd and valgrind. This second edition provides expanded coverage of these topics with new material focused on software engineering, including version control and unit testing. The text enhances their programming skills by explaining programming concepts and comparing common mistakes with correct programs. It also discusses how to use debuggers and the strategies for debugging as well as studies the connection between programming and discrete mathematics. Including additional student and instructor resources available online, this book is particularly appealing as a classroom resource.”-- Provided by publisher.
Identifiers: LCCN 2023035995 (print) | LCCN 2023035995 (ebook) | ISBN 9781032191744 (hbk) | ISBN 9781032189819 (pbk) | ISBN 9781003257981 (ebk)
Subjects: LCSH: C (Computer program language) | Computer programming.
Classification: LCC QA76.73 C153 8824 (print) | LCC QA76.73.C15 (ebook) | DDC 005.13/3--dc23/eng/20231026
LC record available at https://lccn.loc.gov/2023035995
LC ebook record available at https://lccn.loc.gov/2023035995

ISBN: 978-1-032-19174-4 (hbk)
ISBN: 978-1-032-18981-9 (pbk)
ISBN: 978-1-003-25798-1 (ebk)
DOI: 10.1201/9781003257981
Typeset in CR10 font
by KnowledgeWorks Global Ltd.
Publisher’s note: This book has been prepared from camera-ready copy provided by the authors.
Access the Instructor Resources: https://www.routledge.com/Intermediate-C-Programming-2nd-edition/Lu/p/book/9781032191744

# Contents

- List of Figures .................................... xiii
- List of Tables ....................................... xvii
- Foreword for the First Edition ....................... xix
- Recommendations for the First Edition ................ xxi
- Preface .............................................. xxiii
- Acknowledgments ...................................... xxvii
- Source Code .......................................... xxix
- Author and Artist .................................... xxxi

## I Storage: Memory and File

### 1 Program Execution

- 1.1 Compile ........................................ 3
- 1.2 Redirect Output ................................ 5
- 1.3 Problems ....................................... 6
  - 1.3.1 Replace String ............................. 6
  - 1.3.2 Keep Third Column .......................... 6
  - 1.3.3 Find String in a File ...................... 6
  - 1.3.4 Sort by a Column ........................... 6
  - 1.3.5 gcc Warnings ............................... 6
  - 1.3.6 du command ................................. 7
  - 1.3.7 Show End of a File ......................... 7

### 2 Stack Memory

- 2.1 Values and Addresses ........................... 8
- 2.2 Stack .......................................... 9
- 2.3 The Call Stack ................................. 10
  - 2.3.1 The Return Location ........................ 10
  - 2.3.2 Function Arguments ......................... 12
  - 2.3.3 Local Variables ............................ 14
  - 2.3.4 Value Address .............................. 14
  - 2.3.5 Arrays ..................................... 15
  - 2.3.6 Retrieving Addresses ....................... 16
- 2.4 Visibility ..................................... 17
- 2.5 Examine the Call Stack with DDD ................ 19
- 2.6 Problems ....................................... 22
