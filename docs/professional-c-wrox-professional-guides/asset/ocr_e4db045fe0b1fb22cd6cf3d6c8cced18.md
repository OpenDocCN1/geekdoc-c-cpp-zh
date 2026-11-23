+   > Copy constructor and assignment operator
+   > The mutable keyword
+   > Method overloading and default parameters
+   > Friend classes and methods
+   > Managing dynamically allocated memory in objects
+   > static methods and members
+   > Inline methods and the fact that the inline keyword is just a hint for the compiler which can ignore the hint
+   > The key idea of separating interface and implementation classes, which says that interfaces should only contain public methods, and should be as stable as possible; they should not contain any data members or private/protected methods; thus, interfaces can remain stable while implementations are free to change under them.
+   > C++11 initializer lists
+   > C++11 in-class member initializers
+   > C++11 explicitly defaulted and deleted special member functions

# Types of Questions

Questions such as, “What does the keyword mutable mean?” make great phone screening questions. A recruiter may have a list of C++ terms and will move candidates to the next stage of the process based on the number that they get right. You may not know all of the terms that are thrown at you, but keep in mind that other candidates are facing the same questions and it’s one of the few metrics available to a recruiter.

The find-the-bug style of questions is popular among interviewers and course instructors alike. You will be presented with some nonsense code and asked to point out its flaws. Interviewers struggle to find quantitative ways to analyze candidates, and this is one of the few ways to do it. In general, your approach should be to read each line of code and voice your concerns, brainstorming aloud. The types of bugs can fall into these categories:

+   > Syntax errors: These are rare — interviewers know you can find compile-time bugs with a compiler.
+   > Memory problems: These include problems such as leaks and double deletion.
+   > “You wouldn’t do that” problems: This category includes things that are technically correct but are not recommended. For example, don’t use C-style character arrays, use std::string instead.
+   > Style errors: Even if the interviewer doesn’t count it as a bug, point out poor comments or variable names.