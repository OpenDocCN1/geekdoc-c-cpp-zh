
## PART IV: C++ SOFTWARE ENGINEERING

## CHAPTER 23: MAXIMIZING SOFTWARE ENGINEERING METHODS 839

- The Need for Process 840
- Software Life Cycle Models 841
- The Stagewise Model and Waterfall Model 841
- The Spiral Model 843
- The Rational Unified Process 845
- Software Engineering Methodologies 847
- Agile 847
- Scrum 848
- Extreme Programming (XP) 850
- Software Triage 854
- Building Your Own Process and Methodology 854
- Be Open to New Ideas 854
- Bring New Ideas to the Table 855
- Recognize What Works and What Doesn't Work 855
- Don't Be a Renegade 855
- Source Code Control 855
- Summary 857

## CHAPTER 24: WRITING EFFICIENT C++ 859

- Overview of Performance and Efficiency 859
- Two Approaches to Efficiency 860
- Two Kinds of Programs 860
- Is C++ an Inefficient Language? 860
- Language-Level Efficiency 861
- Handle Objects Efficiently 862
- Use Inline Methods and Functions 866
- Design-Level Efficiency 866
- Cache as Much as Possible 866
- Use Object Pools 867
- Profiling 871
- Profiling Example with gprof 872
- Profiling Example with Visual C++ 2010 880
- Summary 882

## CHAPTER 25: DEVELOPING CROSS-PLATFORM AND CROSS-LANGUAGE APPLICATIONS 883

- Cross-Platform Development 884
- Architecture Issues 884
- Implementation Issues 886
- Platform-Specific Features 888

### Cross-Language Development 888

- Mixing C and C++ 889
- Shifting Paradigms 889
- Linking with C Code 892
- Mixing C# with C++ 894
- Mixing Java and C++ with JNI 896
- Mixing C++ with Perl and Shell Scripts 898
- Mixing C++ with Assembly Code 902
- Summary 903

## CHAPTER 26: BECOMING ADEPT AT TESTING 905

- Quality Control 906
- Whose Responsibility Is Testing? 906
- The Life Cycle of a Bug 906
- Bug-Tracking Tools 907
- Unit Testing 909
- Approaches to Unit Testing 909
- The Unit Testing Process 910
- Unit Testing in Action 914
- Higher-Level Testing 921
- Integration Tests 921
- System Tests 923
- Regression Tests 923
- Tips for Successful Testing 924
- Summary 925

## CHAPTER 27: CONQUERING DEBUGGING 927

- The Fundamental Law of Debugging 928
- Bug Taxonomies 928
- Avoiding Bugs 928
- Planning for Bugs 929
- Error Logging 929
- Debug Traces 930
- Asserts 943
- Static Asserts 944
- Debugging Techniques 945
- Reproducing Bugs 945
- Debugging Reproducible Bugs 946
- Debugging Nonreproducible Bugs 947
- Debugging Memory Problems 948
- Debugging Multithreaded Programs 952
- Debugging Example: Article Citations 953
- Lessons from the ArticleCitations Example 966
- Summary 966

## CHAPTER 28: INCORPORATING DESIGN TECHNIQUES AND FRAMEWORKS 967

- "I Can Never Remember How to ..." 968
- ... Write a Class 968
- ... Subclass an Existing Class 969
- ... Throw and Catch Exceptions 970
- ... Read from a File 971
- ... Write to a File 971
- ... Write a Template Class 972
- There Must Be a Better Way 973
- Double Dispatch 973
- Mix-In Classes 979
- Object-Oriented Frameworks 981
- Working with Frameworks 982
- The Model-View-Controller Paradigm 982
- Summary 983

## CHAPTER 29: APPLYING DESIGN PATTERNS 985

- The Iterator Pattern 986
- The Singleton Pattern 987
- Example: A Logging Mechanism 987
- Implementation of a Singleton 987
- Using a Singleton 991
- Singletons and Multithreading 992
- The Factory Pattern 995
- Example: A Car Factory Simulation 995
- Implementation of a Factory 996
- Using a Factory 998
- Other Uses of Factories 1000
- The Proxy Pattern 1000
- Example: Hiding Network Connectivity Issues 1000
- Implementation of a Proxy 1001
- Using a Proxy 1002
- The Adapter Pattern 1002
- Example: Adapting a Logger Class 1002
- Implementation of an Adapter 1003
- Using an Adapter 1004
- The Decorator Pattern 1004
- Example: Defining Styles in Web Pages 1004
- Implementation of a Decorator 1005
- Using a Decorator 1006
- The Chain of Responsibility Pattern 1007
- Example: Event Handling 1008
- Implementation of a Chain of Responsibility 1008
- Using a Chain of Responsibility 1009
- The Observer Pattern 1009
- Example: Event Handling 1009
- Implementation of an Observer 1009
- Using an Observer 1011
- Summary 1012

## APPENDIX A: C++ INTERVIEWS 1013

## APPENDIX B: ANNOTATED BIBLIOGRAPHY 1035

## APPENDIX C: STANDARD LIBRARY HEADER FILES 1045

## INDEX 1053

## INTRODUCTION

FOR MANY YEARS, C++ has served as the de facto language for writing fast, powerful, and enterprise-class object-oriented programs. As popular as C++ has become, the language is surprisingly difficult to grasp in full. There are simple, but powerful, techniques that professional C++ programmers use that don't show up in traditional texts, and there are useful parts of C++ that remain a mystery even to experienced C++ programmers.

Too often, programming books focus on the syntax of the language instead of its real-world use. The typical C++ text introduces a major part of the language in each chapter, explaining the syntax and providing an example. Professional C++ does not follow this pattern. Instead of giving you just the nuts and bolts of the language with little real-world context, this book will teach you how to use C++ in the real world. It will show you the little-known features that will make your life easier, and the reusable coding patterns that separate novice programmers from professional programmers.

## WHO THIS BOOK IS FOR

Even if you have used the language for years, you might still be unfamiliar with the more-advanced features of C++ or might not be using the full capabilities of the language. Perhaps you write competent C++ code, but would like to learn more about design in C++ and good programming style. Or maybe you're relatively new to C++, but want to learn the “right” way to program from the start. This book will meet those needs and bring your C++ skills to the professional level.

Because this book focuses on advancing from basic or intermediate knowledge of C++ to becoming a professional C++ programmer, it assumes that you have some knowledge of the language. Chapter 1 covers the basics of C++ as a refresher, but it is not a substitute for actual training and use of the language. If you are just starting with C++, but you have significant experience in C, you should be able to pick up most of what you need from Chapter 1.

In any case, you should have a solid foundation in programming fundamentals. You should know about loops, functions, and variables. You should know how to structure a program, and you should be familiar with fundamental techniques such as recursion. You should have some knowledge of common data structures such as hash tables and queues, and useful algorithms such as sorting and searching. You don’t need to know about object-oriented programming just yet — that is covered in Chapter 3.

You will also need to be familiar with the compiler you will be using to develop your code. This book does not provide directions for using individual compilers. Refer to the documentation that came with your compiler for a refresher.

## WHAT THIS BOOK COVERS

Professional C++ is an approach to C++ programming that will both increase quality of your code and improve your programming efficiency. This second edition of Professional C++ includes discussions on the new C++11 features throughout the whole book. The new C++11 features are not just isolated to a few chapters or sections, instead, almost all examples have been updated to use those new features when appropriate.

C++11, the full ISO name of which is ISO/IEC 14882:2011(E), is the latest C++ standard. The C++11 standardization process started around the beginning of the millennium. During this process, the draft standard was known as C++0x.

Professional C++ teaches more than just the syntax and language features of C++. It also emphasizes programming methodologies, reusable design patterns, and good programming style. The Professional C++ methodology incorporates the entire software development process — from designing and writing code, to testing, debugging, and working in groups. This approach will enable you to master the C++ language and its idiosyncrasies, as well as take advantage of its powerful capabilities for large-scale software development.

Imagine someone who has learned all of the syntax of C++ without seeing a single example of its use. He knows just enough to be dangerous! Without examples, he might assume that all code should go in the `main()` function of the program, or that all variables should be global — practices that are generally not considered hallmarks of good programming.

Professional C++ programmers understand the correct way to use the language, in addition to the syntax. They recognize the importance of good design, the theories of object-oriented programming, and the best ways to use existing libraries. They have also developed an arsenal of useful code and reusable ideas.

By reading and understanding this book, you will become a professional C++ programmer. You will expand your knowledge of C++ to cover lesser-known and often misunderstood language features. You will gain an appreciation for object-oriented design, and acquire top-notch debugging skills. Perhaps most important, you will finish this book armed with a wealth of reusable ideas that can be applied to your actual daily work.

There are many good reasons to make the effort to be a professional C++ programmer, as opposed to a programmer who knows C++. Understanding the true workings of the language will improve the quality of your code. Learning about different programming methodologies and processes will help you to work better with your team. Discovering reusable libraries and common design patterns will improve your daily efficiency and help you stop reinventing the wheel. All of these lessons will make you a better programmer and a more valuable employee. While this book can't guarantee you a promotion, it certainly won't hurt.
