
Covers C# v6, v7 and .NET Core

## The Absolutely Awesome Book on C# and .NET

Now includes chapters on .NET Core 3.0 & C# 8.0

(Covers C# v6, v7, and .NET Core)

By Damir Arh

Copyright (c) DotNetCurry on behalf of A2Z Knowledge Visuals Pvt Ltd.

ALL RIGHTS RESERVED. No part of this eBook or related content may be reproduced, duplicated, given away, transmitted or resold in any form or by any electronic or mechanical means (electronic, photocopying, recording, or otherwise), including information storage and retrieval systems without written prior permission from DotNetCurry.com.

Please note that much of this publication is based on the practical experience of the author. Although the author has made every reasonable attempt to achieve complete accuracy of the content in this eBook and related content, he assumes no responsibility for errors or omissions or completeness. Also, you should use this information as you see fit, and at your own risk. Your particular situation may not be exactly suited to the text and examples illustrated here; in fact, it's likely that they won't be the same, and you should adjust your use of the information and recommendations, accordingly.

Any trademarks, service marks, product names or named features are assumed to be the property of their respective owners, and are used only for reference. There is no implied endorsement if we use one of these terms.

## Bulk Sales

DotNetCurry.com offers bulk discount on this eBook for libraries and companies.

For more information, please contact A2Z Knowledge Visuals Pvt. Ltd at ebooks@a2zknowledgevisuals.com.

Cover Image By Minal Agarwal (minalagarwal@a2zknowledgevisuals.com).

![](img/b98a38c540857907ae1e7d5272514e49_2_0.png)

![](img/b98a38c540857907ae1e7d5272514e49_2_1.png)

Published in 2019 by A2Z Knowledge Visuals Pvt Ltd.

Cover created by Minal Agarwal

EBook created by Minal Agarwal

EBook Conceptualization by Suprotim Agarwal

Editing and Proofreading by Suprotim Agarwal

EBook Production and Distribution by DotNetCurry.com (A subsidiary of A2Z Knowledge Visuals Pvt Ltd)

Written by Damir Arh and Reviewed by Yacoub Massad

## About The Author

![](img/b98a38c540857907ae1e7d5272514e49_4_0.png)

Damir Arh has many years of experience with software development and maintenance; from complex enterprise software projects, to modern consumer oriented mobile applications. Although he has worked with a wide spectrum of different languages, his favourite language remains C#. In his drive towards better development processes, he is a proponent of test driven development, continuous integration and continuous deployment. He shares his knowledge by speaking at local user groups and conferences, and by blogging, and writing articles.

He has received the prestigious Microsoft MVP award for developer technologies for 7 times in a row.

In his spare time, he's always on the move: hiking, geocaching, running, and sport climbing. You can follow him on twitter @damirarh or read his tutorials at www.dotnetcurry.com/author/damir-arh

## About The Reviewer

![](img/b98a38c540857907ae1e7d5272514e49_4_1.png)

Yacoub Massad is a software developer and architect who works primarily on Microsoft technologies. Currently, he works at Zeva International where he uses C#, .NET, and other technologies to create eDiscovery solutions. He is interested in learning and writing about software design principles that aim at creating maintainable software.

You can follow him on twitter @yacoubmassad and view his blog posts at criticalsoftwareblog.com.

## Preface

I've been using C# regularly ever since the first beta version of .NET framework 1.0, released way back in 2001. At first, I started as a developer, and later started sharing my learnings and experience via blogging. As I gained more knowledge, I started speaking at local user groups and conferences. These activities motivated me to deep dive into the subject, so that I could explain them better and answer more questions I was asked.

Eventually I was recognized as a Microsoft MVP (Most Valuable Professional) for my community contributions. This opened more opportunities for me, including writing articles for the DotNetCurry (DNC) Magazine and now writing this book.

My experience so far reflects in how I have approached the book. I tend to explain the concepts in my own words using examples of dos and don'ts based on my own work and speaking experience. There were topics in the book that required me to do additional research and learn something new in order to explain them in a way I was satisfied with. My ultimate goal for every explanation was that the information should be comprehensible to readers.

### Target audience

The book assumes familiarity with basic programming concepts. Prior experience with C# and .NET framework or .NET Core is recommended. The book will be most beneficial to readers who are already confident with the basics of C# and .NET development, and would like to deepen their knowledge and understanding. The book structure also lends itself well to experienced developers who want to catch up with the latest features or refresh their knowledge about a specific feature or topic.

### What you will learn

.NET and C# have been around for a very long time, but their constant growth means there's always more to learn. To keep up with the ever-changing .NET landscape, sometimes you need succinct and easy to follow information, with just enough detail to speedily grasp the concept, and keep moving ahead. This eBook will cover:

- The difference between .NET framework, .NET Core and .NET Standard, and the current state of all three.
- The role of C#, the Common Language Runtime (CLR) and the Base Class Library (BCL) in C#/.NET development.
- Important details about the C# type system and the language support for object-oriented programming (OOP).
- An overview of built-in collection classes and how they are closely related to generics and the Language Integrated Queries (LINQ).
- Everything you need to know about parallel and asynchronous programming in C# (with emphasis on the async and await keywords).
- Key recent language developments in C# 6.0, C# 7.0 and C# 8.0.

## Software requirements

Most code in the book will work with .NET Core 2.2 on any supported platform. You can find installation instructions on the download page. Exact prerequisites for each platform are listed in the documentation (Windows, Linux or macOS). The only exceptions are:

- Windows-specific features (Windows Forms, Windows Presentation Foundation (WPF) and ASP.NET) require the latest version of .NET framework running on Windows.
- C# 8 topics require .NET Core 3.0 or later.

## Sample code

All code from the book is organized in ready-to-run projects and grouped by chapters. Whenever possible, these are cross-platform .NET Core projects which run on every supported platform from a code editor like Visual Studio 2017 or Visual Studio Code, and even from the command line. For exceptions, requirements are explained in the README.md file of each chapter folder.

You are encouraged to run the code, modify it and further experiment with it.

## Acknowledgements

First and foremost, I must thank Suprotim Agarwal to make this book possible. He originally contacted me with the idea for the book, helped me finalize the table of contents and most importantly, he took care of the publishing process.

Yacoub Massad double checked all the facts stated in the book and made sure that the book is as accurate and comprehensive as possible. More than once, he encouraged me to rewrite a paragraph or rework an example which I had already considered done. I wasn't always happy with it at the time, but in hindsight, I'm glad he did.

There are too many people I have interacted with in the course of my career to list individually, who helped me recognize what developers struggle with. Thanks to them, many explanations and examples in this book are easier to comprehend.

Finally, I must thank Anders Hejlsberg, Mads Torgersen and everyone else who worked on the C# compiler at some point in time. If it weren't for them, there wouldn't be C# and I couldn't have written this book.

To each and every one, once again, thank you very much!
