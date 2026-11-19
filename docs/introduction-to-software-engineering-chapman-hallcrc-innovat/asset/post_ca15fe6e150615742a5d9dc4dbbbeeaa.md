
changed in a bottom-up approach. On the other hand, only modules at a higher level than the faulty module must be changed in a top-down approach. Of course, there is no limitation on changes that occur when the big bang approach is used, which is another objection to the big bang approach to software integration.

You should note that a configuration management system, such as we discussed in Chapter 5, is essential to control change during integration.

It is clear that we must perform exactly the same tests as before in order to ensure that no new errors are introduced. The test log and test results must be used to compare the results before and after the change. This step is called regression testing. It should be noted that this use of the term regression has only a tenuous connection to a term of the same name that is common in statistics.

There is another issue in software integration that might be considered as “software change in the large.” In this situation, major subsystems or even entire COTS products are changed during the integration process. Perhaps a new version of an operating system or a database software package has been released, and the software under integration has to interface with them. This is a relatively common situation in modern competitive software development environments. In this situation, some sort of configuration management is necessary.

The situation is even more complex if the components integrated were written in different programming languages. You are almost certainly to run across this problem in your career. Why? Because of the huge amount of code already written. A check of the website Ohloh.net in May 2014 said that there were 21,500,060,755 lines of open source code that it tracked in public repositories. This included about 4 billion lines of C code, 1.5 billion lines of C++ code, and 1 billion lines of Java code.

Even with such tools and standards as CORBA, the Common Object Model, Interface Definition Language (IDL), and the various “virtual machines” such as the Java virtual machine, there will always be problems due to language differences. Think about the ways that different languages treat exceptions, for example. Do you throw an exception, try an exception, catch an exception, accept an exception, declare an exception, raise an exception, handle an exception, or perhaps use nonlocal C system calls such as longjmp and setjmp? Not all of these may be familiar, but all will cause you difficulty if you try to integrate programs that are written with a mixture of programming languages. See the article by David Chisnall for more information on the problems that can occur when systems interface components written in multiple languages (Chisnall, 2013).

At most colleges and universities, computer science students typically compile their programs frequently, making changes to code in response to logical errors that were detected. There are even more complications during the code entry process, when many students use the compiler to detect typographical or syntax errors.

Most professional software engineers work differently. They may spend much less of their time recompiling and fixing source code, and much more time reading it and trying to get the logic correct the first time. The time spent waiting for programs to compile is better spent in more productive activities, at least in the view of most practicing software professionals.

Indeed, many software systems are so large that compilation occurs infrequently. The compilation and linking process may take so long that it only takes place once a day. It would be useless to have each of one hundred programmers spending precious CPU cycles on compilation, when each one might change a single source code file and therefore none of the programmers knows the correct state of the software at any time. In many organizations, the term *build* is used to describe a compiled version of an entire system.

A complex software system may have many builds before it is released. For example, the source code for Microsoft Windows NT, version 3.51, indicated that this release was build number 1381. (This was the first version of the source code for a Windows operating system provided to me as a university professor and researcher.) Since Microsoft builds its software daily, this indicates the total time that elapsed between the first clean compile of the first version (which was probably a version intended for Microsoft internal use only) and this particular release of the operating system. Restricting compilation of the entire system to once a day is due to the size of the software system. The complete source code and documentation for this release of Windows NT required four compact disks. Most operating systems for desktops and typical laptops have grown considerably over time, so the time needed to create a build will also increase.

Of course, the assumptions of the agile development process preclude the creation of software systems with a build time that may take, say, a complete day.

## 6.12 PERFORMANCE AND STRESS TESTING

Let us suppose that all relevant software modules and objects have passed their unit tests and been integrated into a complete system. Let us also suppose that the software has passed all integration tests. Before the software is released, it often must go through what is known as *performance testing*.

A performance test is just that—it is a means of checking that the software will perform at appropriate levels. There are often requirements specifications that state how fast certain operations will be performed. A typical performance specification might be something such as “the system will process 50,000 transactions per second” or “the system will produce an output of 50 MB per second.” Clearly, these kinds of requirements are common in real-time systems. They are tested by using typical inputs that may be simulations of actual ones expected in operation.

If the software fails a performance test, the performance must be improved. The typical way to do this is to use a profiler. A profiler is a software tool that allows a software engineer to examine where a software system is spending most of its time during program execution.

Profilers typically “instrument” object code by inserting statements at each function entry point or invocation of an object. These inserted statements control timing information, so that the number of times each function is called and the amount of time spent executing each function can be computed and displayed as necessary. Many profilers also compute the amount of time spent executing specified loops within functions.

Profilers often can be run by setting options on compilers, such as `gcc -p file.c` on the Free Software Foundation’s gcc compiler. This inserts the timing mechanisms in the object code.

| Function | No. Calls | Time | Cumulative |
|---|---|---|---|
| main() | 1 | 1:00:00 | 100.0% |
| slow() | 5,000 | 30:00 | 50.0% |
| slower() | 10,000 | 27:30 | 45.8% |
| slowest() | 100,000 | 2:30 | 4.2% |

This output indicates that the software is spending most of its time in the functions slow() and slower(), but that only a tiny portion of the execution time is spent in the function slowest(). A person wishing to improve the performance would only look at the modules slow() and slower() rather than the remaining one that accounts for only 4.2 percent of the execution time, with only a tiny amount of time for each of the 100,000 calls to it.

A related type of testing is stress testing. In this type of testing, the intention is to see what happens when the software system is pushed beyond its limits.

Here is a typical scenario. Suppose that the software meets the requirement of processing 50,000 transactions per second. What happens if the load doubles to 100,000 transactions arriving per second? We expect delays. However, we do not want transactions to never get processed by the system because they never get written to a buffer. We do not want the software to crash under excess load, instead it should respond gracefully.

You should note that heavy loads overwhelm many systems. Even the most casual user of the Internet has experienced long delays due to servers being overloaded and unable to process requests efficiently under heavy load.

Many techniques for improving software fault tolerance are used to improve operation under stress. Techniques such as exceptions in Java, C++, and Ada; rollback techniques such as those of Randell (1975); and denial of service in networks are common approaches to preserve system integrity under stress.

## 6.13 QUALITY ASSURANCE

Ask this basic question about the software you are developing: How can I (or my organization) be sure that the software is of sufficient quality to be released? Of course, there must be a systematic process for making sure that everything works as it should. This systematic process of improving quality is called quality assurance, or QA.

Quality assurance can be performed by the development and testing teams. Often, it is done by a separate team given just the responsibility of guaranteeing quality. There may be a need for, say, ISO9000 quality certification, depending on the project's initial requirements as set by the customer.

The QA team can examine the data on the development process to determine if there are many errors that are showing up during the testing and integration phases. The number of software faults detected before release, often referred to as internal faults, should be decreasing to indicate that many of the faults have been already found and removed. If there is much volatility in the number of faults found in the software, there is reason to
