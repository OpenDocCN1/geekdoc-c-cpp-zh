
## Foreword for the First Edition

Imagine you run a research or development group where writing software is the means to examine new physics or new designs. You look for students or employees who have a technical background in that specific physics or science, yet you also look for some software experience. You will typically find that students will have taken a programming class or have tinkered around with some small programs. But in general, they have never written software with any serious complexity, they have never worked in a team of people, and they are scared to dive into an existing piece of scientific software.

Well, that is my situation. My research group studies electron flow at the nanometer scale in the very transistors that power your future computer. As a faculty member, I have found that most of today's graduated bachelor students in engineering or physical sciences are used to writing small programs in scripting languages and are not even familiar with compiling, practical debugging, or good programming practices.

I believe my situation is not unique but quite common in academia and industry. How can you bring these novices up to speed? How can you give them the day-to-day practical insights fast, that I had to learn through years of slow-cut and try experiences?

Most advanced programming books explain complex or larger programs that are correct and beautiful. There is an analogy here between reading a well-written book and composing a new novel yourself. Literature analysis helps the reader to appreciate the content or the context of a novel. While many people can read a correctly formulated algorithm in C, few people would be able to write this code even if they were given the pseudocode (the storyline). This book provides an entry into writing your own real code in C.

I believe that this new book provides an excellent entry way into practical software development practices that will enable my beginning and even advanced students to be more productive in their day-to-day work, by avoiding typical mistakes and by writing cleaner code, since they understand the underlying implications better. This book will also facilitate the collaborations within the group through exemplary coding styles and practices.

This book explains the importance of detecting hidden problems. A common mistake among most students is that they pay attention to only the surface: the outputs of their programs. Their programs may have serious problems beneath the surface. If the programs generate correct outputs in a few cases, the students believe that the programs are correct. This is dangerous in this connected world: A small careless mistake may become a security threat to large complex systems. Creating a secure and reliable system starts from paying attention to details. This book certainly covers many details where careless mistakes may cause serious problems.

I wished I had this book some 20 years ago after I had read through Kernighan and Ritchie. Back then I began writing a large code base in C after my coding experience in FORTRAN. Passing by reference, passing by value—simple concepts, but this book plays out these concepts in a pedagogically sound approach. I truly like the hands-on examples that are eye-opening.

I recommend this book to anyone who needs to write software beyond the tinkering level. You will learn how to program well. You will learn how to identify and eliminate bugs. You will learn how to write clean code, that cleans up after itself, so it can be called millions of times without crashing your own or someone else's computer. You will learn how to share code with others. All along you will begin to use standard LINUX-based tools such as ddd, valgrind, and others.

Gerhard Klimeck
Reilly Director of the Center for Predictive Materials and Devices (c-PRIMED) and the NCN (Network for Computational Nanotechnology) Professor of Electrical and Computer Engineering at Purdue. Fellow of the Institute of Physics (IOP), the American Physical Society (APS), and Institute of Electrical and Electronics Engineers (IEEE).

## Recommendations for the First Edition

“Intermediate C Programming bridges that critical gap between beginner and expert with clear examples in key areas. This book covers important concepts we use every day in industry when developing and debugging code.”

Harald Smit, Software Manager

“Higher-order cognition occurs when one can analyze disparate parts of problems and issues or perform complicated operations. But advanced, critical thinking requires an assessment of how negative consequences can be avoided. In computer programming education, the leap between beginner-level recognition of syntax and artful, efficient language authoring occurs only when a student can regularly identify and predict likely errors in authored code. Intermediate C Programming provides essential lessons and practice in error analysis. By prioritizing debugging into each lesson, the author compels learners to consider the consequences of coding choices, one block at a time.”

David B. Nelson, Ph.D., Associate Director, Center for Instructional Excellence, Purdue University

“This well-written book provides the necessary tools and practical skills to turn students into seasoned programmers. It not only teaches students how to write good programs but, more uniquely, also teaches them how to avoid writing bad programs. The inclusion of Linux operations and Versioning control as well as the coverage of applications and IDE build students’ confidence in taking control over large-scale software developments. At the end of this learning journey, students will possess the skills for helping others to debug their programs, an important step in building a new generation of programmers who are able to help one another in software development.”

Siau Cheng Khoo, Ph.D., National University of Singapore

“This book is unique in that it covers the C programming language from a bottom-up perspective, which is rare in programming books. Instead of starting with the high-level concepts, which easily get dry and uninspiring for students, the book begins with practical problems and progressively introduces the C concepts necessary to solve those problems. This means that students immediately understand how the language works from a very practical and pragmatic perspective.”

Niklas Elmqvist, Ph.D., Associate Professor and Program Director, Master of Science in Human-Computer Interaction, University of Maryland

All materials, contents, functions, information, products and services made available or accessed are provided “as is”. The authors and the publisher make no warranties or representations of any kind whatsoever, express or implied, concerning the contents, materials, functions, and information or the information, materials, products, and services made available through or in connection with this book. The authors and the publisher make no warranties or representations that the materials, information, contents and services will be error-free, secure, meet your needs or be uninterrupted. The authors and the publisher make no warranties or representations as to the accuracy, reliability and completeness of any information contained in this book. The authors and the publisher disclaim any warranty that the information will be free of viruses, worms, or any other destructive codes. You agree to use and access the information at your own risk.

The authors and the publisher shall not be under any theory of contract, tort, strict liability, negligence or any other legal or equitable theory for any direct, indirect, compensatory, consequential, special, exemplary, punitive, or incidental damages arising out of or in any manner connected with the use of or liable to the materials and information contained on the book.

## Preface

### Why Is This Book Needed?

There are hundreds of books about programming, many of them about C programming. Why do we write this book? Why should you spend time reading it? How is this book different from any other book? We write this book because we perceive a need for it. We think the approach in this book is better.

We divide existing programming books into two types: introductory and advanced. Introductory books assume readers have no background in programming and explain the basic concepts, sometimes starting with the “Hello World!” program. These books explain language features step-by-step: keywords, data types, control structures, file operations, and so on. Every program in these books is short, at most 100 lines of code. Each short program can explain one new concept about the programming language. If we think of learning a computer language as learning a natural language like English, Chinese, French, or Korean, these books teach us how to write sentences and short paragraphs. The second type of book is written for people comfortable with programming. These books describe programs solving real problems, such as computer games or networks. The examples in these books are usually quite long, sometimes thousands of lines of code. The source code can be downloaded from the Internet. These books focus mostly on algorithms, not on how to write programs. Readers won’t find “Hello World” examples in these books. Returning to the natural language analogy, these books teach us how to write short novels, maybe a twenty-page story.

It is difficult to jump from writing a paragraph to writing a novel.

### A Book for Intermediate-Level Readers

To fill this need, we write this book for intermediate-level readers as a second book on programming. Very few books are written for intermediate-level readers. They know something about programming already and are not surprised when they see if or while. They know how to create functions and call functions. They can write short programs, perhaps dozens of lines of code. However, they are not ready to handle thousand-line programs. They make mistakes sometimes. Most books talk about how to write correct programs without much help with avoiding common mistakes. The readers are unfamiliar with many concepts and tools that can help them write better programs. These readers need a stepping stone to take them from being capable of writing short programs to writing real programs.
