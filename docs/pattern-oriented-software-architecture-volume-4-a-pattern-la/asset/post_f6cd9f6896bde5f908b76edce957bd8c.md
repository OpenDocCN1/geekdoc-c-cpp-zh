
WordMongers Ltd, our copy editor, for enhancing our written material. This is the fourth POSA book fostered by Steve, and we look forward to working with him on forthcoming volumes.

Last but not least, we thank our families for their patience and support during the writing of this book!

## About The Authors

### Frank Buschmann

Frank Buschmann is Senior Principal Engineer at Siemens Corporate Technology in Munich, Germany. His research interests include object technology, software architecture, product lines, model-driven software development, and patterns. He has published widely in all these areas, most visibly in his co-authorship of the first two POSA volumes [POSA1] [POSA2], and the last two POSA volumes, this book and [POSA5]. Frank was a member of the ANSI C++ standardization committee X3J16 from 1992 to 1996, initiated the first EuroPLoP conference in 1996, co-edited several books on patterns [PLoPD3] [SFHBS06], and serves as an editor of the Wiley Series in Software Design Patterns. In his development work at Siemens, Frank has led architecture and implementation efforts for several large-scale industrial software projects, including business information, industrial automation, and telecommunication systems.

When not at work Frank spends most of his time enjoying life with his wife Martina and daughter Anna, having fun riding his horse Eddi, watching the time go by in Munich beer gardens, getting excited when watching his favorite soccer team Borussia Dortmund, dreaming when listening to a performance at the Munich opera, and relaxing with rare Scotch single malts before bedtime.

### Kevlin Henney

Kevlin Henney is an independent consultant based in Bristol, UK. His work involves teaching, mentoring, and practicing across his areas of interest, which include programming languages and techniques, software architecture, patterns, and agile development. His clients range from global firms to smaller start-ups that are involved in the worlds of systems software, telecommunications, embedded systems, middleware development, business information, and finance.

Kevlin is a regular speaker at software conferences, and has also been involved with the organization of many conferences, including EuroPLoP. He has been involved with the C++ standard through the BSI and ISO, as well other language standardization efforts. Kevlin is also known for his writing, which has included conference papers and regular (and irregular) columns for many publications, including C++ Report, C/C++ Users Journal, Java Report, JavaSpectrum, Application Development Advisor, The Register, EXE, and Overload.

In what passes for spare time, Kevlin enjoys spending time with Carolyn, his wife, and Stefan and Yannick, their two sons. This takes in Lego, toy fixing, reading, and the odd beer or glass of wine.

### Douglas C. Schmidt

Doug Schmidt is a Professor of Computer Science and Associate Chair of the Computer Science and Engineering program at Vanderbilt University, Nashville, Tennessee, USA. His research focuses on patterns and pattern languages, optimization principles, and empirical analysis of techniques that facilitate the development of quality of service (QoS)-enabled component middleware and model-driven engineering tools that support distributed real-time and embedded systems.

Doug is an internationally recognized expert on patterns, object-oriented frameworks, real-time middleware, modeling tools, and open-source development. He has published over 300 papers in top technical journals and conferences, has co-authored books on patterns [POSA2] and C++ network programming [SH02] [SH03], and has also co-edited several popular books on patterns [PLoPD1] and frameworks [FJS99a] [FJS99b]. In addition to his academic research, Doug has led the development of ACE, TAO, CIAO, and CoSMIC, which are widely used open-source middleware frameworks and model-driven engineering tools that contain a rich set of reusable components, implemented using the patterns presented in this book.

In his rare spare time, Doug enjoys spending time with his wife Lori and their son Bronson, as well as weight-lifting, guitar playing, debating world history and politics, and driving Chevy Corvettes.

## Guide To The Reader

> You can have it all. You just can't have it all at once.
> Oprah Winfrey

This book is structured so that you can read it in various ways. The most straightforward way is to read it from cover-to-cover. If you know where you want to go, however, you can choose your own route through the book. In this case, the following hints can help you decide which topics to focus on and the order in which to read them.

## Introduction to Patterns and Pattern Languages

This book presents a distributed computing *pattern language*, which is a family of interrelated patterns that define a process for systematically resolving problems that arise when developing software for distributed systems. We designed the book to help you use these patterns in your daily software development activities, to create working, sustainable software architectures for distributed systems. It is not a comprehensive tutorial *about* patterns and pattern languages in general, however, since we assume that you are familiar with both concepts.

If this book is your initial exposure to patterns, we suggest you first read the introduction to patterns in *A System of Patterns* [POSA1] and *Design Patterns* [GoF95]. Both books explore the fundamental concepts and terminology related to patterns for software architectures and designs. If you are familiar with patterns, but not with pattern languages, we recommend you read Chapter 1, *On Patterns and Pattern Languages*, and the white paper on *Software Patterns* by James O. Coplien [Cope96], which outline the concept of pattern languages in enough detail to allow you to benefit from the distributed computing pattern language to this book. Both the above briefly also explore advanced aspects of the pattern concept that go beyond the fundamental ideas presented in [POSA1] and [GoF95].

## Introduction to Distributed Computing

This book assumes that you are familiar with the key concepts and mechanisms of distributed computing. Chapter 2, *On Distributed Systems*, describes briefly the benefits and challenges of distributed computing and summarizes technologies for supporting distribution, but does not discuss distributed computing and distributed systems in detail. The chapter is intended to provide the overall theme of the book: to achieve the benefits of distributed computing, you must explicitly and thoughtfully address the challenges associated with it, guided by patterns in our language.

If you need more background information on distributed computing, we recommend Distributed Systems: Principles and Paradigms by Andrew S. Tanenbaum and Maarten van Steen [TaSte02] and Reliable Distributed Systems by Ken Birman [Bir05].

## Introduction to the Pattern Language for Distributed Computing

Before you start reading all or selected patterns in our pattern language, we suggest you read Chapter 3, On the Pattern Language. This chapter introduces you to our language as a whole, focusing on:

- Its intent, scope, and audience.
- The general structure of the language, the key topics and challenges in distributed computing it addresses, and the concrete patterns it contains.
- The pattern form and notation we use to describe and illustrate the patterns in the language.

The chapter also serves as a general map to the pattern language, so that you will know where you are when reading a particular pattern or set of patterns. This map helps to keep you from losing the forest for the trees when reading specific details on each pattern.

## The Pattern Language in Action

Part II of this book, A Story, presents a concrete example of how our pattern language for distributed computing can be applied in practice on a warehouse management process control system. Through the story of the construction of a real-world system we illustrate how our pattern language for distributed computing can inform the architectures and developers of high-quality software systems. If you learn best by example, we recommend you to read the story before you read the pattern language in depth, although the story also works
