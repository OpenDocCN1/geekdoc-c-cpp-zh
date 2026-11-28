
- 11.2 Iterating the hierarchy 385
- 11.2.1 The shape of our data 385
- 11.2.2 Abstracting the ingredients 389
- 11.3 Traversing the hierarchy 397
- 11.4 Going on further 399
- 12 The expression problem 402
- 12.1 Introduction 402
- 12.2 Data and operations 403
- 12.3 Data-centric approach with subclassing 407
- 12.4 Operation-centric approach with subclassing 410
- 12.5 Generic operation-centric approach 412
- 12.6 Generic data-centric approach 415
- 12.7 OO decomposition with abstract types 417
- 12.8 Operation-centric decomposition with abstract types 421
- 12.9 Summary 424
- 13 A computer algebra system 426
- 13.1 Mechanical symbol manipulation 426
- 13.2 The grammar 427
- 13.3 Basic data model 428
- 13.4 Experimenting with the data model 429
- 13.5 Basic operations 430
- 13.5.1 Finding the derivative of a function 430
- 13.5.2 Simplifying an expression 432
- 13.5.3 Pretty-printing expressions 433
- 13.6 Putting it all together 436
- 13.7 Functions of more than one variable 437
- 13.8 Summary and further reading 437
- Appendix A: Multimedia processing 439
- Appendix B: Distributing a Scala application along with Scala itself 441
- Appendix C: Working with the compiler and the interpreter 449
- Appendix D: Scala's grammar 463
- References 470
- Name index 474
- Subject index 475

## Preface

## What is Scala?

Scala is a relatively new programming language that was designed by Martin Odersky and released in 2003. The distinguishing features of Scala include a seamless integration of functional programming features into an otherwise object-oriented language. Scala owes its name to its ability to scale, that is, it is a language that can grow by providing an infrastructure that allows the introduction of new constructs and data types. In addition, Scala is a concurrent programming language, thus, it is a tool for today as well as tomorrow. Scala is a compiled language. Its compiler produces bytecode for the Java Virtual Machine, thus allowing the (almost) seamless use of Java tools and constructs from within Scala. The language has been used to rewrite Twitter's back-end services. In addition, almost all of Foursquare's infrastructure has been coded in Scala. This infrastructure is used by several companies worldwide (for example, Siemens, Sony Pictures Imageworks).

## Who should read this book?

The purpose of this book is twofold: first to teach the basics of Scala and then to show how Scala can be used to develop real applications. Unlike other books on Scala, this one does not assume any familiarity with Java. In fact, no previous knowledge of Java is necessary to read this book, though some knowledge of Java would be beneficial, especially in the chapter on GUI applications. On the other hand, the book assumes that readers do have a very basic understanding of programming concepts. In particular, we expect readers to be familiar with terms like compiler, interpreter, (character) string, etc. Thus, the book can be used by anyone who has done some high school computer programming. However, the book covers a number of subjects that are quite advanced and so are appropriate for readers with a good background in both programming and mathematics. Sections describing such topics are marked with an asterisk (*).

1 http://www.twitter.com (a.k.a. Twitter) is a free social networking and micro-blogging service.
2 http://foursquare.com is a location-based social networking service.

The intended audience of this book includes computer science students as well as computing professionals. Obviously, students and practitioners of related fields and areas (for example, mathematics, physics, electrical and computer engineering, etc.) will find this book quite beneficial.

## The book in detail

Essentially, the book is divided in two parts – the first seven chapters introduce most of the language constructs and related software modules, while the remaining six chapters present various applications of Scala. In particular, the first chapter of the book is an introduction to the basic ideas described in the rest of the book. In particular, it describes the basic ideas behind object-orientation, functional programming, and language extensibility, while it concludes with a comparison and discussion of programming languages similar to Scala.

In Chapter 2 we gradually introduce the various basic concepts and ideas of Scala. In particular, we present the “basic” data-types, classes and objects, methods and operators, and functions. Then we introduce some important predefined types/classes: sets, hash tables, lists and strings. In addition, we discuss other important features such as memo functions, regular expressions, annotations, etc.

Pattern matching is another important feature of Scala that can be used to define useful structures like trees. In Chapter 3 we introduce traits in order to show how behaviors can be mixed in using them. Next, we discuss function objects. Polymorphism is an important characteristic of object-orientation and therefore is an important part of Scala. We discuss all aspects of Scala polymorphism, even higher-order polymorphism. We also discuss streams, setters and getters, memo functions, and we conclude with a discussion of monads.

Chapter 4 is about parser builders, that is, tools that can be used to implement language processors. After introducing the so-called basic parser combinators, we show how they can be used to build the interpreter of a relatively simple programming language. The chapter concludes with a short description of domain-specific languages and monadic parsing.

XML processing is a basic characteristic of Scala. In Chapter 5 we discuss how one can create and manipulate XML content using Scala. In addition, we show how to perform a number of important operations such as scanning and printing. Also, we show how to produce XHTML content with Scala.

In Chapter 6 we show how to program GUI applications using Scala. In particular, we show how to use a number of GUI components such as frames, all sorts of buttons, labels, text fields, dialogs, menus, tabs, and tables. In addition, we show how to implement applets in Scala. The chapter concludes with a short discussion of functional graphics.

It was said above that Scala is a concurrent programming language in the sense that it includes a number of features that facilitate concurrent programming. Chapter 7 is dedicated to these facilities. In particular, we discuss threads and synchronization, animation using threads, mailboxes (a precursor of actors), and actors.

Chapter 8 deals with a ubiquitous abstraction, that of paths. Paths are used mainly to describe file locations. Although our design and implementation is heavily influenced by file-based APIs, we place paths in a more general algebraic context.

Chapter 9 moves from path modeling to file system hierarchies modeling by using the now widely accepted notion of a virtual file system (VFS). We build three VFS implementations: a traditional file system, one based on zip (compressed archives) files and finally a memory-based VFS.

Chapter 10 introduces the concept of file matching, inspired by Unix-related terminology and tools. But instead of just reproducing known behavior, we take full advantage of Scala's DSL definition abilities and make file searches more user-friendly than ever.

Chapter 11 extends the basic idea of the previous chapter, regarding the methodologies to search for the appropriate files. It presents two complementary techniques: one based on the classical notion of iteration and the other based on the emerging notion of traversal. During the course of study, we discover not so traditional ways to abstract over our data and clearly show how a pre-read depth-first search can share almost the same codebase with a breadth-first search. We conclude with a set of thought provoking remarks on the interplay between iteration and traversal.

Chapter 12 introduces and analyzes the expression problem, a not so widely known software design problem. Since its essence lies at the frontier of combining data with operations, we feel that this particular problem should be brought to the attention of a wider audience. Based on work by well-known researchers (including the creator of Scala, Martin Odersky) we build a small code library that follows a consistent set of naming conventions in order to help us tackle the expression problem.

Chapter 13 is a short chapter that shows how one can easily construct a relatively simple computer algebra system.

There are four appendices. The first one briefly discusses how one can construct multimedia applications with Scala. The second one shows how we can use the open-source tool Proguard to package Scala applications along with the Scala
