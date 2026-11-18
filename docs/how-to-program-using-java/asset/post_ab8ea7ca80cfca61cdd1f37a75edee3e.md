
It became apparent that a different way of programming computers was needed. The existing way of working was too close to the machine’s way of operating; the programmer was being forced to think at too low a level. This led to the development of the first programming languages expressed in a form that was more convenient to human programmers.

This was an improvement but it was not ideal. Every computer had its own language and programming any computer was still a complex and time-consuming task. A language was needed that would be easier to use and that could be used on any computer. A “high level” language was needed.

This idea had been seen before. At the end of the Second World War Konrad Zuse had developed a high level language that he called Plankalkul. This was never implemented, but it remains as the first high level programming language ever described.

The first language to be implemented and used was FORTRAN, first released in 1957. FORTRAN was designed mainly for mathematical applications and was highly portable; FORTRAN programs would run unaltered on many different types of computers. Languages based closely on the original version of FORTRAN are still popular for many mathematical applications today.

Many more languages followed. Some were designed to be truly general-purpose and others were designed for particular types of application. Notable languages include:

- **Lisp** Lisp was designed specifically for List Processing applications. It is still used today in some areas of artificial intelligence.

- **Algol** Algol offered programmers the ability to express algorithms in a neat and concise way. In many ways it is the earliest ancestor of Java.

- **COBOL** COBOL was designed for applications in business. It offered sophisticated features for processing large files of data to produce the sorts of reports that managers needed. Decisions made in the development of COBOL programs in the early years of computing led to most of the panic surrounding the “Y2K Crisis” at the start of this century.

- **BASIC** As programming languages developed there was a need to train new programmers. BASIC was a language designed for beginners; it included all the features of most other languages and was a fine learning tool. Most of the early home microcomputers in the 1980s provided a version of BASIC as their programming language.

- **Simula** Simula was a special-purpose language, designed to carry out simulations in applications such as queuing theory. In a way it is also an ancestor of Java as it introduced the concept of an object.

## Java

We come now to Java. Java is the latest in a proud family of languages. Its origins can probably be traced back to a language called BCPL. BCPL was developed at Cambridge University in the late 1960s as an alternative to FORTRAN. BCPL was developed by Martin Richards while he was visiting the Massachusetts Institute of Technology (MIT); it became widely used by those working on the new Unix operating system there.

A more direct ancestor can be found in the B language also developed at MIT in the late 1960s and early 1970s. B was designed as a programming language for developing systems on Unix, which was yet another project being developed at MIT. B was developed, extended, and refined and eventually evolved into a new language, imaginatively named C. C was first fully described in “The C Programming Language” by Brian Kernighan and Dennis Ritchie in 1978. C became one of the most popular programming languages, if not the most popular, in the 1980s and 1990s. It is still widely used today.

In the early 1980s an extension to C was proposed by Bjarne Stroustrup; this was C++ which is essentially a development of C with extensions to support something called object-oriented programming. Stroustrup was influenced by Simula and wanted to extend C to include object-oriented facilities. C++ offers significant advantages over C for many applications, although even Stroustrup himself has remarked that C is still to be preferred in some areas. The key choice; C++ can be used as an object-oriented language or it can be used in a more traditional, C-like, way. This flexibility means that C++ became one of the most popular programming languages in a whole range of applications.

Java can in a way be seen as a further development of C++, although it was developed from a “clean slate”. The history of C++ and its development means that it is effectively a hybrid language, in some ways it is an object-oriented language while in others it is more traditional. Java is a much more pure object-oriented language.

Java was developed by a group led by James Gosling at Sun Microsystems. It started out as part of something called the “Green Project”, a research and development project started by Sun to try to look ahead to future trends in computing. The project developed various electronic gadgets aimed at the consumer market. These gadgets needed to be programmed and so a new language, originally called Oak, was developed. Oak is the language that eventually became Java; rumour has it is that the name was changed when the Green Project discovered that there was already a programming language called Oak. The name “Java” has a lot to do with coffee, a very popular drink among computer programmers; the Java logo of a steaming coffee cup can be seen on Sun’s Java web pages to this day (and versions of are liberally spread around this book!).

Java is now one of the most popular programming languages around. Its heritage and design means that programs written in Java can run unaltered on all sorts of computers and devices (I have a mobile phone that can run small Java programs). This design is based around something called the Java Virtual Machine (or JVM), which we will meet later on. The JVM is, incidentally, written in C.

The history of programming languages is quite fascinating in its own right. There are pointers to help you find out more in the Further Reading section at the back of the book. You might want to check out some more details of the history of Java, and perhaps even see what James Gosling himself has to say about it. If you understand how a language has developed you can often understand why it works the way it does.

![](img/88ab59a8a914ad6d2054af193af2fe40_34_0.png)

There are no real examples in this chapter (I did say that some chapters wouldn't have any!), but here's an illustration of something that you should remember while you learn to program:

*Many programming languages are basically the same.*

This is simple to illustrate. A first example is something called a loop, and in particular a “for” loop. Look at these for loops written in a few programming languages:

```
Pascal for i := 1 to 10 do
BASIC for i = 1 to 10
C for (i = 0; i < 10; i ++)
C++ for (i = 0; i < 10; i ++)
Java for (i = 0; i < 10; i ++)
```

Take it from me that each of these five has pretty much exactly the same effect in a program. They are examples of the same type of command in five languages designed for quite different purposes. Even if you don't yet understand what a for loop achieves, you should be able to see the similarities (yes, the C, C++, and the Java are all exactly the same).

Computer programming languages evolve. When someone designs a new language, they include all the basic features that are found in other languages, and it makes sense to use a way of expressing them that is similar to these other languages; for one thing it makes the new language easier to learn and therefore more likely to be adopted.

Here's another example. This is a conditional statement (a statement that lets a program make a choice), in this case testing whether some value (called x) is less than 10:

```
Pascal if x < 10 then
Python if x < 10:
C if (x < 10)
C++ if (x < 10)
Java if (x < 10)
```

Once again the C, C++, and Java are the same, which is to be expected as C++ is a development of C (in fact all valid C programs are also valid C++ programs) and Java is based closely on C++. But the examples in the other two languages look very similar, as would examples in many more languages.

Remember this. You are not just learning Java. You are learning to program and you are learning principles that you will be able to apply in many other languages.

![](img/88ab59a8a914ad6d2054af193af2fe40_35_0.png)

- 1.1 If you have access to the World-Wide Web look up some information about some of the main figures in the development of C, C++, Java, and object-oriented programming. Dennis Ritchie, Brian Kernighan, Bjarne Stroustrup, and James Gosling all have homepages that can be found quickly and easily. There is a list of web search engines at the back of the book.

- 1.2 An important part of your development as a computer programmer is that you know something about other figures whose work has been fundamental to the development of programming. Use the web to find out more about Charles Babbage, Lady Ada Lovelace, Alan Turing, and Grace Hopper.

- 1.3 In this chapter a recipe for chocolate cake was shown as an example of an everyday thing that has some of the same characteristics as a computer program. List at least two other everyday things that have the same characteristics.

- 1.4 Look around you know. What things around you have computer programs inside them? Who do you imagine wrote them, and how?

- 1.5 If you have access to a computer running Microsoft Windows press Control-Alt-Delete and click on Task Manager. Under the “Applications” tab you’ll find a list of the programs running on the computer. See if you can discover what some of them do.

- 1.6 Alternatively, if you have a Unix system, type top at the shell prompt and look at the output. This shows you all the processes (programs) running on the computer. See if you can find out what some of them actually do.
