+   4.1.3 BridJ ....................................................................4-7

+   4.1.4 Simplified Wrapper and Interface Generator ............................4-9

+   4.1.5 HawtJNI ....................................................................4-11

+   4.2 Test Results ....................................................................4-11

+   4.3 Java Calling Java, C Calling C ............................................4-15

+   4.4 Calling from C to Java .......................................................4-16

+   4.5 Summary of Tools and Libraries for Calling from Java to C .............4-16

+   5 Java, Graphics Processing Units, and OpenCL™................................5-1

+   6 Java Frameworks for Multi-Node Work..........................................6-1

+   6.1 Comparing Grid Computing Frameworks Capabilities in the Abstract.....6-1

+   6.2 Five Java Compute Grid Frameworks ........................................6-3

+   6.2.1 Message Passing Interface...............................................6-4

+   6.2.2 Parallel Java ..............................................................6-4

+   6.2.3 Java Parallel Processing Framework ...................................6-4

+   6.2.4 GridGain .................................................................6-5

+   6.2.5 Storm ......................................................................6-6

+   6.2.6 Akka .......................................................................6-7

+   6.3 Feature Comparisons ..........................................................6-8

+   6.4 Framework Performance ......................................................6-12

+   6.5 Java Framework Summary and Observations...................................6-17

+   7 Writing Java Code for Performance.............................................7-1

+   7.1 Minimize Memory Allocation within Repeated Processing Paths ............7-1

+   7.2 Preallocate Working Buffers and Structures..................................7-1

+   7.3 Use StringBuilder for Repeated Concatenation..............................7-2

+   7.4 Use SLF4J For Good Logging Performance and Simple Syntax ...............7-2

+   7.5 Minimize Iterator Creation to Reduce Jitter and Garbage Collector Activity ....7-3

+   7.6 Consider Alternative Collection Classes ....................................7-3

+   7.7 Inheritance and Use of the Final Keyword ...................................7-4

+   7.8 Avoid Allocating Java-Side Data If It Is Repeatedly Passed to Native Libraries ..7-5

+   7.9 Use Lazy Instantiation and Deferred Initialization If Application Startup Needs Expediting ................................................7-5

+   7.10 Cache Read-Only References to Instance and Class Fields .................7-5

+   7.11 Alternatives to Conditional Compilation ...................................7-5

+   7.12 “Warm” Key Code Paths........................................................7-6

+   7.13 Share the Central Processing Unit Cores ...................................7-6