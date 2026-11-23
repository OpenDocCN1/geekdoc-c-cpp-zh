
- RUP as a Product 868
- RUP as a Process 869
- RUP in Practice 869
- Scrum 869
- Roles 870
- The Process 870
- Benefits of Scrum 871
- Drawbacks of Scrum 872
- Extreme Programming 872
- XP in Theory 872
- XP in Practice 876
- Software Triage 876
- Building Your Own Process and Methodology 877
- Be Open to New Ideas 877
- Bring New Ideas to the Table 877
- Recognize What Works and What Doesn't Work 877
- Don't Be a Renegade 878
- Source Code Control 878
- Summary 880

## CHAPTER 25: WRITING EFFICIENT C++ 881

- Overview of Performance and Efficiency 882
- Two Approaches to Efficiency 882
- Two Kinds of Programs 882
- Is C++ an Inefficient Language? 882
- Language-Level Efficiency 883
- Handle Objects Efficiently 884
- Pass-by-Reference 884
- Return-by-Reference 886
- Catch Exceptions by Reference 886
- Use Move Semantics 886
- Avoid Creating Temporary Objects 886
- The Return-Value Optimization 887
- Pre-allocate Memory 888
- Use Inline Methods and Functions 888
- Design-Level Efficiency 889
- Cache Where Necessary 889
- Use Object Pools 890
- An Object Pool Implementation 891
- Using the Object Pool 893

### Profiling 894

- Profiling Example with gprof 895
- First Design Attempt 895
- Profiling the First Design Attempt 898
- Second Design Attempt 900
- Profiling the Second Design Attempt 901
- Profiling Example with Visual C++ 2017 902
- Summary 907

## CHAPTER 26: BECOMING ADEPT AT TESTING 909

### Quality Control 910

- Whose Responsibility Is Testing? 910
- The Life Cycle of a Bug 910
- Bug-Tracking Tools 912

### Unit Testing 913

- Approaches to Unit Testing 914
- The Unit Testing Process 915
- Define the Granularity of Your Tests 915
- Brainstorm the Individual Tests 917
- Create Sample Data and Results 918
- Write the Tests 918
- Run the Tests 919
- Unit Testing in Action 919
- Introducing the Microsoft Visual C++ Testing Framework 920
- Writing the First Test 921
- Building and Running Tests 922
- Negative Tests 923
- Adding the Real Tests 923
- Debugging Tests 927
- Baking in the Glorious Light of Unit Test Results 927

### Higher-Level Testing 927

- Integration Tests 928
- Sample Integration Tests 928
- Methods of Integration Testing 929
- System Tests 929
- Regression Tests 930

### Tips for Successful Testing 930

- Summary 931

## CHAPTER 27: CONQUERING DEBUGGING

- The Fundamental Law of Debugging 934
- Bug Taxonomies 934
- Avoiding Bugs 934
- Planning for Bugs 935
- Error Logging 935
- Debug Traces 937
- Debug Mode 937
- Ring Buffers 942
- Assertions 945
- Crash Dumps 946
- Static Assertions 947
- Debugging Techniques 948
- Reproducing Bugs 948
- Debugging Reproducible Bugs 949
- Debugging Nonreproducible Bugs 950
- Debugging Regressions 951
- Debugging Memory Problems 951
- Categories of Memory Errors 952
- Tips for Debugging Memory Errors 954
- Debugging Multithreaded Programs 956
- Debugging Example: Article Citations 957
- Buggy Implementation of an ArticleCitations Class 957
- Testing the ArticleCitations class 960
- Lessons from the ArticleCitations Example 969
- Summary 969

## CHAPTER 28: INCORPORATING DESIGN TECHNIQUES AND FRAMEWORKS

- “I Can Never Remember How to...” 972
- ...Write a Class 972
- ...Derive from an Existing Class 974
- ...Use the Copy-and-Swap Idiom 975
- ...Throw and Catch Exceptions 976
- ...Read from a File 976
- ...Write to a File 977
- ...Write a Template Class 977
- There Must Be a Better Way 979
- Resource Acquisition Is Initialization 979
- Double Dispatch 981
- Attempt #1: Brute Force 982
- Attempt #2: Single Polymorphism with Overloading 983
- Attempt #3: Double Dispatch 984
- Mixin Classes 985
- Designing a Mixin Class 986
- Implementing a Mixin Class 987
- Using a Mixin Class 988

### Object-Oriented Frameworks 988

- Working with Frameworks 988
- The Model-View-Controller Paradigm 989
- Summary 990

## CHAPTER 29: APPLYING DESIGN PATTERNS 991

### The Iterator Pattern 992

### The Singleton Pattern 993

- Example: A Logging Mechanism 993
- Implementation of a Singleton 994
- Using a Singleton 997

### The Abstract Factory Pattern 997

- Example: A Car Factory Simulation 998
- Implementation of a Factory 999
- Using a Factory 1002
- Other Uses of Factories 1003

### The Proxy Pattern 1004

- Example: Hiding Network Connectivity Issues 1004
- Implementation of a Proxy 1004
- Using a Proxy 1005

### The Adaptor Pattern 1006

- Example: Adapting a Logger Class 1006
- Implementation of an Adaptor 1007
- Using an Adaptor 1008

### The Decorator Pattern 1008

- Example: Defining Styles in Web Pages 1008
- Implementation of a Decorator 1009
- Using a Decorator 1010

### The Chain of Responsibility Pattern 1010

- Example: Event Handling 1011
- Implementation of a Chain of Responsibility 1011
- Chain of Responsibility without Hierarchy 1012

### The Observer Pattern 1014

- Implementation of an Observer 1014
- Implementation of an Observable 1015
- Using an Observer 1016
- Summary 1016

## CHAPTER 30: DEVELOPING CROSS-PLATFORM AND CROSS-LANGUAGE APPLICATIONS 1017

### Cross-Platform Development 1018

- Architecture Issues 1018
- Size of Integers 1018
- Binary Compatibility 1019
- Address Sizes 1020
- Byte Order 1020
- Implementation Issues 1021
- Compiler Quirks and Extensions 1021
- Library Implementations 1022
- Platform-Specific Features 1022

### Cross-Language Development 1024

- Mixing C and C++ 1024
- Shifting Paradigms 1024
- Linking with C Code 1028
- Calling C++ Code from C# 1030
- Calling C++ Code from Java with JNI 1031
- Calling Scripts from C++ Code 1033
- Calling C++ Code from Scripts 1034
- A Practical Example: Encrypting Passwords 1034
- Calling Assembly Code from C++ 1036
- Summary 1038

## APPENDIX A: C++ INTERVIEWS 1039

## APPENDIX B: ANNOTATED BIBLIOGRAPHY 1063

## APPENDIX C: STANDARD LIBRARY HEADER FILES 1075

## APPENDIX D: INTRODUCTION TO UML 1083

## INDEX 1087

## INTRODUCTION

For many years, C++ has served as the de facto language for writing fast, powerful, and enterprise-class object-oriented programs. As popular as C++ has become, the language is surprisingly difficult to grasp in full. There are simple, but powerful, techniques that professional C++ programmers even that don't show up in traditional texts, and there are useful parts of C++ that remain a mystery even to experienced C++ programmers.

Too often, programming books focus on the syntax of the language instead of its real-world use. The typical C++ text introduces a major part of the language in each chapter, explaining the syntax and providing an example. Professional C++ does not follow this pattern. Instead of giving you just the nuts and bolts of the language with little practical context, this book will teach you how to use C++ in the real world. It will show you the little-known features that will make your life easier, and the programming techniques that separate the novices from professional programmers.

## WHO THIS BOOK IS FOR

Even if you have used the language for years, you might still be unfamiliar with the more-advanced features of C++, or you might not be using the full capabilities of the language. Perhaps you write competent C++ code, but would like to learn more about design and good programming style in C++. Or maybe you're relatively new to C++, but want to learn the “right” way to program from the start. This book will meet those needs and bring your C++ skills to the professional level.

Because this book focuses on advancing from basic or intermediate knowledge of C++ to becoming a professional C++ programmer, it assumes that you have some knowledge of the language. Chapter 1 covers the basics of C++ as a refresher, but it is not a substitute for actual training and use of the language. If you are just starting with C++, but you have significant experience in another programming language such as C, Java, or C#, you should be able to pick up most of what you need from Chapter 1.

In any case, you should have a solid foundation in programming fundamentals. You should know about loops, functions, and variables. You should know how to structure a program, and you should be familiar with fundamental techniques such as recursion. You should have some knowledge of common data structures such as queues, and useful algorithms such as sorting and searching. You don’t need to know about object-oriented programming just yet—that is covered in Chapter 5.

You will also need to be familiar with the compiler you will be using to develop your code. Two compilers, Microsoft Visual C++ and GCC, are introduced later in this introduction. For other compilers, refer to the documentation that came with your compiler.
