# # 44

# # Compatibility

> > *You go ahead and follow your customs,  
> > and I'll follow mine.*
> >
> > – C. Napier

+   - Introduction
+   - C++11 Extensions  
+     Language Features; Standard-Library Components; Deprecated Features; Coping with Older C++ Implementations
+   - C/C++ Compatibility  
+     C and C++ Are Siblings; “Silent” Differences; C Code That Is Not C++; C++ Code That Is Not C
+   - Advice

# ## 44.1 Introduction

This chapter discusses the differences between Standard C++ (as defined by ISO/IEC 14882-2011) and earlier versions (such as ISO/IEC 14882-1998), Standard C (as defined by ISO/IEC 9899-2011) and earlier versions (such as Classic C). The purposes are

+   - To concisely list what is new in C++11
+   - To document differences that can cause problems for a programmer
+   - To point to ways of dealing with problems

Most compatibility problems surface when people try to upgrade a C program to a C++ program, try to port a C++ program from an older version of C++ to a newer one (e.g., C++98 to C++11), or try to compile C++ using modern features with an older compiler. The aim here is not to enumerate every possible compatibility problem but rather to list the most frequently occurring problems and present their standard solutions.

When you look at compatibility issues, a key question to consider is the range of implementations under which a program needs to work. For learning C++, it makes sense to use the most