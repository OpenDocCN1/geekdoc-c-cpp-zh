
![](img/265a42bff2d6586a2228a1507e329219_0_0.png)

## Implementing C# 11 and .NET 7.0

Learn how to build cross-platform apps with .NET Core

![](img/265a42bff2d6586a2228a1507e329219_0_1.png)

Fiodar Sazanavets

![](img/265a42bff2d6586a2228a1507e329219_0_2.png)

## Implementing C# 11 and .NET 7.0

Learn how to build cross-platform apps with .NET Core

Fiodar Sazanavets

![](img/265a42bff2d6586a2228a1507e329219_2_0.png)

www.bpbonline.com

Copyright © 2023 BBP Online

All rights reserved. No part of this book may be reproduced, stored in a retrieval system, or transmitted in any form or by any means, without the prior written permission of the publisher, except in the case of brief quotations embedded in critical articles or reviews.

Every effort has been made in the preparation of this book to ensure the accuracy of the information presented. However, the information contained in this book is sold without warranty, either express or implied. Neither the author, nor BBP Online or its dealers and distributors, will be held liable for any damages caused or alleged to have been caused directly or indirectly by this book.

BBP Online has endeavored to provide trademark information about all of the companies and products mentioned in this book by the appropriate use of capitals. However, BBP Online cannot guarantee the accuracy of this information.

First published: 2023

Published by BBP Online
WeWork
119 Marylebone Road
London NW1 5PU
UK | UAE | INDIA | SINGAPORE

ISBN 978-93-55513-281

www.bpbonline.com

## Dedicated to

To my mother, Liliya Sazanavets, and to the memory of my father, Dzmitry Sazanavets, who sadly isn't with us anymore. To my wife, Olga Sazanavets

## About the Author

Fiodar Sazanavets is a Microsoft MVP (Most Valuable Professional) and a senior software engineer with over a decade of professional experience. He primarily specializes in .NET and Microsoft stack. He is enthusiastic about creating well-crafted software that fully meets business needs. He enjoys teaching aspiring developers and sharing his knowledge with the developers' community.

Throughout his career, he has built software of various types and various levels of complexity in multiple industries. This includes a passenger information management system for a railway, distributed smart clusters of IoT devices, e-commerce systems, financial transaction processing systems, and more.

## About the Reviewers

- Vache Chek is currently a senior software engineer with a specialization in backend and cloud computing.

Science and technology have been a constant source of fascination for him since his teenage years, when he began programming as a hobby on his Commodore 64 at the age of 13. Over time, his passion for programming grew, and he eventually pursued it as a career. Despite being self-taught, he has found that the most effective way to enhance his skills is by sharing his knowledge with others.

- Kratika Jain is an Enthusiastic Senior Software Developer eager to contribute to team success through hard work, attention to detail, and excellent organizational skills in leading and managing multiple projects while ensuring code quality, security, design pattern, and test cases with continuous integration build processes. She has participated in Agile project management and developed backend applications using Asp.NET, MVC, .NET CORE, Entity Framework, SQL server, and knowledge of software patterns and practices.

## Acknowledgement

I want to thank all the people who have supported and mentored me throughout my career. This includes Dikaios Papadogkonas, Vache Chek, Ian Turner, Paul Eccleston, Frank Lawrence, and all the other people I have worked or collaborated with.

## Preface

Welcome to this book about C# 11 and .NET 7! If you are a software developer, you have probably heard of C# and .NET, and you may have used them to create desktop, web, or mobile applications. C# is modern, object-oriented programming language developed by Microsoft, while .NET is a powerful and flexible software framework for building applications for Windows, Linux, macOS, and other platforms.

This book is intended for developers who want to learn the latest features and enhancements in C# 11 and .NET 7. Whether you are a beginner or an experienced programmer, this book will provide you with the knowledge and skills you need to take advantage of the latest developments in C# and .NET.

In this book, you will learn about the new language features in C# 11, such as raw literal strings, improved date handling, and using generic maths. You will also discover the new APIs and improvements in .NET 7, such as a more intuitive command line interface, new functionality in the core libraries, and new project templates.

Moreover, this book will guide you through the development of practical applications using C# 11 and .NET 7. You will learn how to create web applications using ASP.NET Core, mobile applications using .NET MAUI, and compiled in-browser code by using Blazor. Although these technologies are not new, all of them have been enhanced quite significantly with the latest .NET update and this book will demonstrate these enhancements.

This book will also teach you how to use some more advanced .NET tools. You will learn how to build and run artificial intelligence models by using ML.NET. You will also learn how to build distributed applications by using the latest containerization capabilities of .NET.

I hope you will enjoy reading this book as much as I enjoyed writing it. Happy coding!

Chapter 1: Getting Familiar with .NET 7 Application Structure - introduces the reader to .NET 7 and provides a full set of instructions on how to get started, even if you have never used .NET before.

We will first set up our development environment. As you can build .NET apps on either Windows, Mac, or Linux, you will be shown what integrated development environments (IDEs) or code editor you can install on the operating system of your choice.

We will then create a basic .NET application based on the Console Application template. Once the application has been created, we will examine the structure of a .NET project. Then we will write some code, which will enable us to get familiar with the basic C# syntax along with its inbuilt data types.

## Chapter 2: Overview of C# 11 Features

demonstrates many exciting new features have been added to C# 11 to make the lives of developers easier and make the process of writing software more efficient. And this chapter will showcase all these features.

We will first cover struct auto-default, which allows struct-based objects to have their property values set to default values of their data types. This would prevent exceptions from being accidentally thrown. Next, we will cover generic attributes. This feature allows developers to use the generics feature of C# while defining attributes. This makes it easier to work with annotation in the code.

Afterwards, we will talk about sequence pattern matching. This feature gives developers more flexibility while comparing collections. Then we will move on to the new string-related features of the language. These include new raw string literals and multi-line interpolated strings. We will complete the chapter by looking at the required object members and static interface members.

## Chapter 3: What is New in .NET 7

focuses on the new features that have been added to the .NET platform itself, which consists of the SDK, build tools and the core libraries. We will start by going through the SDK and build tool improvements. The new features in these areas include the improvement to the command line interface, compiler optimization and so on.

Then we will cover various improvements to the core libraries, which come from Microsoft and System namespaces. The new features that have been added to these libraries include better observability improvements, new JSON features, improved RegEx, the ability to use TAR compression and several other improvements. Finally, we will go through the deprecated features of .NET 7 and breaking changes that have been introduced into the platform.
