
## Web Programming

## Step by Step

## SECOND EDITION

![](img/b9238616310716971170a44e5b96fc70_0_0.png)

Marty Stepp Jessica Miller Victoria Kirst

Digitized by the Internet Archive in 2023 with funding from Kahle/Austin Foundation

## Web Programming
Step by Step

## Second Edition

- Marty Stepp
- Jessica Miller
- Victoria Kirst

University of Washington
authors@webstepbook.com

independently self-published via Lulu.com

http://www.webstepbook.com/

Published independently through Lulu, Inc.
Cover Design: Victoria Kirst
Chapter Artwork: Sylvia Tashvev
Text and Layout Design: Victoria Kirst, Marty Stepp
Figures and Illustrations: Victoria Kirst
Copy Editing and Proofreading: Sylvia Tashvev
Indexing: Marty Stepp
System Administrator and Server Resources Manager: Morgan Doocy

Access supplemental materials, errata, and other resources from our World Wide Web site:

- http://www.webstepbook.com/

The example programs and applications presented in this textbook have been included for their instructional value. They have been tested but are not offered nor guaranteed for any specific purpose other than educational value. The authors do not offer any warranty or representation for the correctness or usage of these examples, nor does it accept any liabilities with respect to these programs or applications.

ISBN 978-1-105-57878-6

Copyright © Marty Stepp, Jessica Miller, and Victoria Kirst. All rights reserved. No part of this publication may be reproduced, stored in a retrieval system, or transmitted in any form or by any means, electronic, mechanical, photocopying, recording, or otherwise, without the prior written permission of the authors.

## Dedications

To my brothers, Dave and Mike. I’m so proud of what you both have become in your lives so far, and I cherish the memories of the times we spent together when we were young. Congratulations to Mike on earning his Ph.D. in computer science, the culmination of his lifetime of study and hard work. Special thanks to Dave and wife Aimee for bringing us their beautiful daughter, Geneva. She adds a new generation of life and love to our family and brings all of us closer together.
-- Marty

To my family and friends for allowing me to borrow time from nurturing our relationships to work on this book. Thanks especially to Martin giving up your free time to work on this project; it is always a pleasure and great learning experience to work with you.
-- Jessica

Thanks to my family for being a constant source of kindness and support, thanks to my friends for putting up with my social negligence, and thanks to Marty and Jessica for letting me join them in making this book! It has been a wonderful, memorable experience.
-- Victoria

## Preface

Alongside the increasing importance of the web has come high demand for web-savvy developers. Computer science programs have been slow to react to this, but many are now offering web programming courses. In our own experience, we find that learning web programming is full of its own unique pitfalls. Students need a textbook that not only introduces the languages used on the web but also clarifies difficult concepts unique to web programming, techniques for design and debugging, and solving common errors.

This book comes into existence because of an introductory web programming course that was added to the University of Washington's computer science program a few years ago. We tried teaching this course using some of the existing web programming books, but we felt that they were inadequate. Despite the cutting-edge nature of the web, many existing web programming textbooks seem like they were written many years ago. Some show example programs that only work properly in Microsoft's Internet Explorer browser on Windows. We also felt that other web textbooks were too language-driven. Each chapter covers a web language (such as HTML or JavaScript) in its entirety, when it is neither practical nor advisable to try to do so. Lastly, most web books choose to cover too many server-side programming languages, and often provide incomplete coverage of each one. We were put off by this focus on breadth over depth.

This textbook focuses on the university classroom setting and on being the best textbook for college students. We have tried to maintain a pace, topic order, and writing style directed at students. We focus on depth and clear coverage of each topic instead of the brisk style in many web books. We use a problem-solving (rather than language-driven) approach, in which each chapter is designed to prepare students for a new programming assignment rather than just explaining details of syntax of web languages like HTML and JavaScript. We consider it extremely important to discuss design, debugging techniques, common errors that can occur during web programming, how to spot them, and how to fix them. We have also made it a point of emphasis to include well-conceived pedagogical resources such as self-check problems, sample exercises and assignments, and end-of-chapter case studies. This is also a heavily class-tested textbook with a large repository of supporting materials such as homework assignments, exams, lecture slides, web tutorials and links.

We also try to embrace the modern "Web 2.0" spirit that seems lacking in other web texts. This includes lengthy coverage of Ajax and dynamic web pages throughout several chapters; strict adherence to the latest W3C web standards, to ensure pages that work on all browsers and devices; and examples that encompass real web applications in a modern style. We present multi-tier web architectures and the separation of presentation, logic, and data. We also focus on W3C web standards, so that all code and pages shown will display properly in all web browsers.

The book is intended for university-level students who have completed a CS1 course in a modern object-oriented language such as Java. Apart from a basic knowledge of computer programming, the book will be written for a broad range of students, computer science majors and non-majors alike, and will not assume lengthy programming experience beyond basic fundamentals (loops, if/else, types, procedures, arrays, objects). The book could be used for the web development course like the University of Washington's, where less than one fourth of the students go on to major in Computer Science or Computer Engineering, or in a more advanced majors-only course that explores web programming in greater detail.

## About the Second Edition

Three years after initial publication, we are pleased to bring you the second edition of Web Programming Step by Step. This edition adds several new topic areas and updates much of the content to be in line with modern revisions to the related web languages and technologies. Three chapters of new content have been added:

- Chapter 7: Web Design. A detailed introduction to designing and creating web sites that look good, attract visitors, and are easy to use and accessible.

- Chapter 14: Cookies and Sessions. A discussion of cookies as a vehicle for stateful interaction between a client and server, and sessions built on top of them to allow complex and secure interaction such as user logins; a user login system is presented as a case study.

- Chapter 15: Web Security. Long overdue, we now present and discuss many of the most important attacks and concerns related to writing secure web sites. We present attacks and vulnerabilities along with code remedies and specific examples.

We have also made the following major revisions and additions to existing chapters and content:

- HTML5: All code examples have been modified to use the new features of the HTML5 version of the web's document language. We introduce new tags such as audio, video, meter, and datalist, as well as many of the new HTML form controls and attributes. Throughout the book, new HTML5 features are marked with the HTML5 "shield" logo:

- CSS3: We now introduce many of the new features of CSS3 styling, including multi-column text layouts, opacity and transparency, rounded borders, custom font embedding, scalable backgrounds, text transformations, pseudo-class selectors, and more. Throughout the book, new CSS3 features are marked with the CSS3 "shield" logo:

- JSON: In addition to XML we now cover the popular data interchange format. This expressively simple data format is becoming wildly popular for exchanging data on the web.

- JavaScript/DOM: Our DOM coverage has been updated to include nice features such as the innerHTML and classlist properties, and the document.querySelectorAll method. We also present some helpful new usage patterns in JavaScript such as the "module pattern."

- PDO database library: The first edition demonstrated database access through the use of mysql_* functions, which are now considered poor style because they work only with the MySQL database engine. This edition is converted to the database-independent PDO library.

- Object-oriented programming: We now show the basic syntax for creating and using classes of objects in PHP and for creating and using objects in JavaScript.

- More SQL: Expanded coverage of SQL to include clauses such as GROUP BY and HAVING.

- Syntax reference: New appendix with quick reference tables of major functions and commands for HTML, CSS, PHP, JavaScript, SQL, and more.

Of course, other minor changes, fixes, and additions have been made throughout the text. Along with the new textbook content itself comes our usual set of updated course materials provided online, such as lecture slides, lab and section handouts, homework assignment ideas, and more.

Overall we're very pleased that we are able to bring you this new content. We realize that there may still be topics you wish were present in this textbook or were covered in more detail, but we hope that this newly updated edition will address many of the most glaring omissions and features that needed updating from the first edition. Thank you for your feedback and support for our fledgling textbook, which has allowed us to bring you this new and improved edition!
