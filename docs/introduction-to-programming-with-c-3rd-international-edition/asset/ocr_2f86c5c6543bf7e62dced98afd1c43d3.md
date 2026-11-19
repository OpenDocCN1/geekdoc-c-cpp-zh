the time—for example, while waiting for data to be transferred from a disk or waiting for other system resources to respond. A multiprogramming OS takes advantage of this situation by allowing multiple programs to use the CPU when it would otherwise be idle. For example, multiprogramming enables you to use a word processor to edit a file at the same time as your Web browser is downloading a file.

Multithreading allows a single program to execute multiple tasks at the same time. For instance, a word-processing program allows users to simultaneously edit text and save it to a disk. In this example, editing and saving are two tasks within the same application. These two tasks may run concurrently.

Multiprocessing, or parallel processing, uses two or more processors together to perform subtasks concurrently and then combine solutions of the subtasks to obtain a solution for the entire task. It is like a surgical operation where several doctors work together on one patient.

+   1.18 What is an operating system? List some popular operating systems.
+   1.19 What are the major responsibilities of an operating system?
+   1.20 What are multiprogramming, multithreading, and multiprocessing?

# 1.5 History of C++

C++ is a general-purpose, object-oriented programming language.

C, C++, Java, and C# are related. C++ evolved from C. Java was modeled after C++. C# is a subset of C++, with some features similar to Java. If you know one of these languages, it is easy to learn the others.

C evolved from the B language, which evolved from the BCPL (Basic Combined Programming Language). Martin Richards developed BCPL in the mid-1960s for writing operating systems and compilers. Ken Thompson incorporated many features from BCPL in his B language and used it to create early versions of the UNIX operating system at Bell Laboratories in 1970 on a DEC PDP-7 computer. Both BCPL and B are typeless—that is, every data item occupies a fixed-length “word” or “cell” in memory. How a data item is treated—for example, as a number or as a string—is the responsibility of the programmer. Dennis Ritchie extended the B language by adding types and other features in 1971 to develop the UNIX operating system on a DEC PDP-11 computer. Today, C is portable and hardware independent. It is widely used for developing operating systems.

C++ is an extension of C, developed by Bjarne Stroustrup at Bell Laboratories during 1983–1985. C++ added a number of features that improved the C language. Most important, it added the support of using classes for object-oriented programming. Object-oriented programming can makes programs easy to reuse and easy to maintain. C++ could be considered a superset of C. The features of C are supported by C++. C programs can be compiled using C++ compilers. After learning C++, you will be able to read and understand C programs as well.

An international standard for C++, known as C+98, was created by the International Standard Organization (ISO) in 1998. The ISO standard is an attempt to ensure that C++ is portable—that is, your programs compiled using one vendor’s compiler can be compiled without errors from any other vendor’s compiler on any platform. Since the standard has been around for a while, all the major vendors now support the ISO standard. Nevertheless, the C++ compiler vendors may add proprietary features into the compiler. So, it is possible that your program may compile fine by one compiler but may need to be modified in order to be compiled by a different compiler.

A new standard, known as C++11, was approved by ISO in 2011. C++11 added new features into the core language and standard library. These new features are very useful for