
- Figure 6-5. Synchronous Throughput Over 10 GbE ........................ 6-16
- Figure 6-6. Asynchronous Throughput Over 10 GbE ...................... 6-17
- Figure A-1. Java and Scala Red-Black Insert and Get Performance..... A-3
- Figure A-2. Matrix Multiplication Comparing Java and Scala .......... A-4
- Figure A-3. Comparison of Java and Scala FFT .......................... A-5
- Figure B-1. CPython and Jython Matrix Multiply (without NumPy) ..... B-2
- Figure B-2. PyPy and Java Matrix Multiply (without NumPy) .......... B-2
- Figure B-3. CPython and Jython Red-Black Tree Test .................. B-3
- Figure B-4. PyPy and Java Red-Black Tree Test ........................ B-4
- Figure B-5. CPython and Jython Times to Invoke Native Library Methods ... B-4
- Figure B-6. CPython and Jython Call Times ............................ B-5

## List of Tables

- Table 2-1. Relative Speedup Due to Warming............................................................2-4
- Table 2-2. JVM Overhead in Memory Allocation Intensive Test ...................................2-17
- Table 3-1. Normalized Parallelization Time Comparisons at “Half” Loading....................3-19
- Table 3-2. Normalized Parallelization Time Comparisons with Full Loading.....................3-22
- Table 4-1. Array-Focused Comparison of Java Native Callout Options ............................4-12
- Table 4-2. Comparison of Bridging Tools....................................................................4-18
- Table 5-1. Java-Based OpenCL Libraries, JOCL and Java OpenCL ................................5-2
- Table 5-2. Java-Based OpenCL Libraries, JavaCL and LWJGL........................................5-3
- Table 6-1. Framework Feature Comparison (1 of 2).....................................................6-9
- Table 6-2. Framework Feature Comparison (2 of 2).....................................................6-11
- Table 6-3. Measured Best Case Latency....................................................................6-13
- Table B-2. Relative Matrix Multiply Performance for Java, Jython, CPython, and PyPy ....B-1
- Table C-1. Java Libraries for Numerical Computing (1 of 2)........................................C-1
- Table C-2. Java Libraries for Numerical Computing (2 of 2)........................................C-2
- Table D-1. Percentage Processor Load For Synchronous Tests......................................D-1
- Table D-2. Percentage Processor Load For Asynchronous Tests.....................................D-2

## Code Listings

- Listing 2-1. Java Matrix Multiply Kernel ........................ 2-5
- Listing 2-2. Java FFT Kernel .................................... 2-10
- Listing 2-3. Kernel for Generating Linear Recursive Sequences ......... 2-12
- Listing 2-4. Kernel for Simple Filling ............................ 2-12
- Listing 3-1. Worker Task ........................................ 3-2
- Listing 3-2. Example of Parallel Execution Using Timer and CountDownLatch ..... 3-5
- Listing 3-3. Example of Parallel Execution Using the ExecutorService .......... 3-9
- Listing 3-4. Example of Parallel Execution Using Java 7 Fork/Join ............. 3-12
- Listing 3-5. Example of Parallel Execution Using the Parallel Java Library .... 3-14
- Listing 3-6. Example of Parallel Execution Using the Javolution Library ....... 3-16
- Listing 4-1. C Test Methods with Integer Arguments ....................... 4-4
- Listing 4-2. C Test Methods with Array Arguments ........................ 4-4
- Listing 4-3. Manually Created JNI Code for Test Methods with Integer Arguments ... 4-5
- Listing 4-4. C Manually Created JNI Code for Test Methods with Array Arguments ... 4-6
- Listing 4-5. Java JNA Class ........................................... 4-7
- Listing 4-6. BridJ Proxy Class with Proxy Array Arguments ............... 4-8
- Listing 4-7. BridJ Proxy Class with Array Addresses ..................... 4-9
- Listing 4-8. Example SWIG Interface File Using Java-side Arrays ......... 4-10
- Listing 4-9. Example SWIG Interface File Using C-side Arrays ............ 4-10
- Listing 4-10. Example HawtJNI Annotated Java API ........................ 4-11
- Listing 6-1. Java Object Used in Ping-Pong Tests ........................ 6-13
- Listing 7-1. Parent Class ............................................. 7-4

This page intentionally left blank.

## 1 Introduction

### 1.1 Motivation and Intended Audience

This work is intended for developers of high performance code, especially those of high performance embedded computing (HPEC) applications. HPEC can cover a range from smaller read-only memory (ROM)-based devices to larger multi-board, disk-based, turn-key systems. This study is focused on the latter.

HPEC software includes not just computational processing but also management and infrastructure software for communication, processor/core allocation, task management, job scheduling, fault detection, fault handling, and logging. HPEC software development has required extensive software development to get the highest performance relative to limitations on size, weight, and power dissipation. In the past, these limitations often drove the choice between dedicated logic or programmable processors.

There have been significant improvements in processing capabilities relative to these limitations as processor feature sizes have shrink over time and additional processor cores have become available in commodity processor designs—resulting in the trend to move away from dedicated logic and specialty programmable processors to commodity-based processors. As the hardware and run-time executives of sensor platform are updated, such software is often discarded and new versions are redesigned and re-implemented. As a result of this additional processing capability, it is now possible to apply more robust software options for HPEC—ranging from fuller-featured operating systems to Java™. Java frameworks support portability between multiple hardware and operating system platforms. Utilizing Java frameworks would reduce redesign and re-implementation. There exist numerous commercial and open source Java frameworks that provide hardware-independent, ready solutions to multi-processor infrastructure needs. Java’s potential for fewer defects, enhanced code safety, and code reuse spanning an Internet-scale repository of frameworks, libraries, and tools cannot be dismissed. There is also a large talent pool of Java developers that could potentially be tapped for development.

The premise of this report is that it is possible to mix Java and C (and optimized native libraries) and maintain good performance. The question is how to mix these? Does Java perform well by itself? Are there algorithms that are best implemented in one or the other? If Java calls C or native libraries what is the overhead? What are the best ways to code Java? How much of a performance “hit” should one expect due to dynamic memory allocation and the garbage collector’s automatic cleanup?

To mix Java and C, the design engineer will want to make design trade-offs based on initial quantitative expectations of what those trade-offs might mean to performance. This report attempts to quantify some of these expectations by testing Oracle® Hotspot™-based Java in different ways and comparing the results to those for equivalent C code. This report also documents coding patterns that lead to good performing Java code.

Today’s processor systems usually include graphics processing units (GPU) that can be invoked from the main central processing unit (CPU). Again this report provides the results of quantitative experiments to determine how much Java overhead one might expect when using GPUs.

Embedded turn-key systems often utilize more than one processing node to handle the load and to provide reserve and/or failover capability. This report looks at the capabilities of Java
