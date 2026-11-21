
## murach's ASP.NET 4.5 web programming with C# 2012

Mary Delamater
Anne Boehm

Authors: Mary Delamater Anne Boehm
Editor: Mike Murach
Cover design: Zylka Design
Production: Maria Spera

## Books for .NET developers

- Murach's C# 2012
- Murach's ASP.NET 4.5 Web Programming with C# 2012
- Murach's ADO.NET Database Programming with C#
- Murach's Visual Basic 2012
- Murach's ASP.NET 4.5 Web Programming with VB 2012
- Murach's ADO.NET Database Programming with VB

## Books for open-source web developers

- Murach's HTML5 and CSS3
- Murach's JavaScript and jQuery
- Murach's JavaScript and DOM Scripting
- Murach's PHP and MySQL

## Books for Java programmers

- Murach's Java Programming
- Murach's Java Servlets and JSP (2nd Ed.)
- Murach's Android Programming

## Books for database programmers

- Murach's SQL Server 2012 for Developers
- Murach's MySQL
- Murach's Oracle SQL and PL/SQL

For more on Murach books, please visit us at www.murach.com

© 2013, Mike Murach & Associates, Inc.
All rights reserved.
Printed in the United States of America
10 9 8 7 6 5 4 3 2 1
ISBN: 978-1-890774-75-2

## Contents

Introduction xix

### Section 1 The essence of ASP.NET programming

- Chapter 1 An introduction to ASP.NET programming 3
- Chapter 2 How to develop a one-page web application 31
- Chapter 3 How to use HTML5 and CSS3 with ASP.NET applications 77
- Chapter 4 How to develop a multi-page web application 117
- Chapter 5 How to test and debug ASP.NET applications 165

### Section 2 ASP.NET essentials

- Chapter 6 How to use the standard server controls 191
- Chapter 7 How to use the validation controls 231
- Chapter 8 How to work with state, cookies, and URL encoding 263
- Chapter 9 How to use master pages 295
- Chapter 10 How to use themes 323
- Chapter 11 How to use site navigation and ASP.NET routing 341

### Section 3 ASP.NET database programming

- Chapter 12 An introduction to database programming 371
- Chapter 13 How to use SQL data sources 399
- Chapter 14 How to use the GridView control 441
- Chapter 15 How to use the DetailsView and FormView controls 481
- Chapter 16 How to use the ListView and DataPager controls 521
- Chapter 17 How to use object data sources with ADO.NET 551

### Section 4 Finishing an ASP.NET application

- Chapter 18 How to secure a web site 597
- Chapter 19 How to authenticate and authorize users 613
- Chapter 20 How to use email, custom error pages, and back-button control 649
- Chapter 21 How to configure and deploy ASP.NET applications 679

### Section 5 Going to the next level

- Chapter 22 How to use ASP.NET Ajax 701
- Chapter 23 How to create and use WCF and Web API services 733
- Chapter 24 An introduction to ASP.NET MVC 763

### Reference Aids

- Appendix A How to install and use the software and downloadable files 795

## Expanded contents

### Section 1 The essence of ASP.NET programming

### Chapter 1 An introduction to ASP.NET programming

- An introduction to web applications.......4
- Two pages of a Shopping Cart application.......4
- The components of a web application.......6
- How static web pages are processed.......8
- How dynamic web pages are processed.......10
- An introduction to ASP.NET development.......12
- Five ways to develop ASP.NET applications.......12
- Three environments for developing ASP.NET applications.......14
- The components of the .NET Framework.......16
- How state is handled in ASP.NET applications.......18
- How an ASP.NET application works.......20
- The user interface for the Future Value application.......20
- The files used by the Future Value application.......22
- The aspx code for the Default form.......24
- The C# code for the Default form.......26

### Chapter 2 How to develop a one-page web application

- How to work with ASP.NET web sites.......32
- How to start a new web site.......32
- How to add a web form to a web site.......34
- How to work with the Visual Studio IDE.......36
- How to add folders and files to a web site.......38
- How to open or close an IIS Express web site.......40
- How to convert a file-system web site to IIS Express.......42
- How to use Visual Studio to build a web form.......44
- How to enter the HTML for a web form.......44
- How to add a table to a form.......46
- How to add web server controls to a form.......48
- How to set the properties of the controls.......48
- Common properties for web server controls.......50
- How to add validation controls to a form.......52
- An introduction to the validation controls.......52
- How to use the required field validator.......54
- How to use the range validator.......54
- How to work with unobtrusive validation.......56
- The aspx code for the Future Value form.......58
- How to add C# code to a form.......62
- How to use the Code Editor.......62
- How to use page and code events.......64
- The C# code for the Future Value form.......66
- How to test a web application.......68
- How to run an IIS Express web site.......68
- How to view the HTML that's sent to the browser.......70

### Chapter 3 How to use HTML5 and CSS3 with ASP.NET applications

### The Future Value application with CSS formatting ....................78

- The user interface ............................................................78
- The HTML that's generated for a new form....................................78
- The aspx code for the application............................................80
- The CSS style sheet for the application......................................82

### The HTML and CSS skills that you need ....................................84

- How to code HTML elements ....................................................84
- How to use the HTML5 semantic elements .....................................86
- How to use the div and span elements with HTML5.............................88
- How to provide CSS styles for an HTML page..................................89
- How to code the basic CSS selectors ........................................92
- How to code CSS rule sets and comments......................................94
- How to ensure cross-browser compatibility ..................................96

### Visual Studio features for working with HTML ............................98

- How to use the features for entering HTML ..................................98
- How to add the attributes for the WAI-ARIA accessibility standards.......100

### Visual Studio features for working with CSS ..............................102

- How to create and edit an external style sheet..............................102
- How to use Visual Studio to create and modify styles......................104
- How to use the Apply Styles window..........................................106
- How to use the CSS Properties window........................................108
- How to use the Manage Styles window.........................................110

### Chapter 4 How to develop a multi-page web application

### Introduction to the Shopping Cart application ............................118

- The two pages the Shopping Cart application ................................118
- The files and folders used by the Shopping Cart application ................120

### How to work with multi-page web sites ....................................122

- How to create a web site that has starting folders and files................122
- How to change the starting page for a web site .............................124
- How to rename or delete folders and files ..................................124
- How to add a class to a web site ...........................................126
- How to redirect or transfer to another page ................................128
- How to use cross-page posting ..............................................130
- How to code absolute and relative URLs .....................................132

### How to create and use data sources .......................................134

- How to create an SQL data source ...........................................134
- How to configure an SQL data source ........................................136
- How to bind a drop-down list to a data source ..............................138
- How to use C# code to get data from a data source ..........................140

### How to use session state ....................................................142

- How session state works ......................................................142
- How to work with data in session state .....................................144

### The business classes of the Shopping Cart application.......................146

- The members of the three business classes ..................................146
- The code for the Product class .............................................148
- The code for the CartItem class ............................................148
- The code for the CartItemList class ........................................150
