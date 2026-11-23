
## Using the Visual C++ 2010 Debugger

This section explains the same debugging procedure as described in the previous section, but uses the Microsoft Visual C++ 2010 debugger instead of Code::Blocks.

First, you need to create a project. Start VC++ and click on File ➤ New Project. In the project template tree on the left, select Visual C++ ➤ Win32. Then select the Win32 Console Application template in the list in the middle of the window. At the bottom you can give a name for the project and a location where to save it. Specify ArticleCitations as the name, choose a folder where to save the project, and click the OK button. A wizard will open. Click the Next button, select Empty Project, and click Finish.

Once your new project is loaded, you can see a list of project files in the Solution Explorer. If this docking window is not visible, go to View ➤ Solution Explorer. Right click the ArticleCitations project in the Solution Explorer and click Add ➤ Existing Item. Add all the files from the ArticleCitations\VisualStudio folder in the downloadable code archive to the project. Your Solution Explorer should look similar to Figure 27-5.

![](img/54b594caaf7430c479dc1b5dd490a4e6_996_0.png)

Now you can compile the program; click on Build ➤ Build Solution.

Copy the paper1.txt and paper2.txt test files to your ArticleCitations project folder, which is the folder containing the ArticleCitations.vcxproj file.

Run the application with Debug ➤ Start Debugging, and test the program by first specifying the paper1.txt file. It should properly read the file and output the result to the console. Then, type paper2.txt, which causes the VC++ debugger to break the execution. You will get a message saying “Unhandled exception” in which you need to click the Break button.

At this point, you should inspect the call stack, Debug ➤ Windows ➤ Call Stack. In this call stack, you need to find the first line that contains code that you wrote. This is shown in Figure 27-6.

![](img/54b594caaf7430c479dc1b5dd490a4e6_996_1.png)

Just as with gdb and Code::Blocks, you see that the problem is in the ArticleCitations copy constructor. You can double click that line in the call stack to jump to the right place in the code. Then click on Debug ➤ Windows ➤ Autos to inspect variables. In the list of variables you can find the src parameter. Click on the plus sign to expand the data members of the src variable. Figure 27-7 shows how it looks.

![](img/54b594caaf7430c479dc1b5dd490a4e6_996_2.png)

From this window, you see that src.mNumCitations is five, while it should be zero. The reason and the fix is exactly the same as earlier.

## Lessons from the ArticleCitations Example

You might be inclined to disregard this example as too small to be representative of real debugging. Although the buggy code is not lengthy, many classes that you write will not be much bigger, even in large projects. Thus, this example corroborates the message from Chapter 26 about the importance of unit testing. Imagine if you had failed to test this example thoroughly before integrating it with the rest of the project. If these bugs showed up later, you and other engineers would have to spend more time narrowing down the problem before you could debug it as shown here. Additionally, the techniques shown in this example apply to all debugging, large scale or small.

## SUMMARY

The most important concept in this chapter was the Fundamental Law of Debugging: Avoid bugs when you're coding, but plan for bugs in your code. The reality of programming is that bugs will appear. If you've prepared your program properly, with error logging, debug traces, asserts, and static asserts, then the actual debugging will be significantly easier.

In addition to these techniques, this chapter also presented specific approaches for debugging bugs. The most important rule when actually debugging is to reproduce the problem. Then, you can use message-based debugging or a symbolic debugger to track down the root cause. Memory errors present particular difficulties, and account for the majority of bugs in C++ code. This chapter described the various categories of memory bugs and their symptoms, and showed examples of debugging errors in a program.

## Incorporating Design Techniques and Frameworks

### WHAT'S IN THIS CHAPTER?

- An overview of C++ language features that are common but involve easy-to-forget syntax
- What the double dispatch technique is and how to use it
- How to use mix-in classes
- What frameworks are

One of the major themes of this book has been the adoption of reusable techniques and patterns. As a programmer, you tend to face similar problems repeatedly. With an arsenal of diverse approaches, you can save yourself time by applying the proper technique to a given problem.

A design technique is a standard approach for solving a particular problem in C++. Often, a design technique aims to overcome an annoying feature or language deficiency. Other times, a design technique is a piece of code that you use in many different programs to solve a common C++ problem.

This chapter focuses on design techniques — C++ idioms that aren't necessarily built-in parts of the language, but are nonetheless frequently used. The first part of this chapter covers the language features in C++ that are common but involve easy-to-forget syntax. Most of this material is a review, but it is a useful reference tool when the syntax escapes you. The topics covered include:

- Reading from a file
- Writing to a file
- Defining a template class

The second part of this chapter focuses on higher-level techniques that build upon C++ language features. These techniques offer a better way to accomplish everyday programming tasks. Topics include:

- The double dispatch technique
- Mix-in classes

This chapter concludes with an introduction to frameworks, a coding technique that greatly eases the development of large applications.

### "I CAN NEVER REMEMBER HOW TO ..."

Chapter 1 compares the size of the C standard to the size of the C++ standard. It is possible, and somewhat common, for a C programmer to memorize the entire C language. The keywords are few, the language features are minimal, and the behaviors are well defined. This is not the case with C++. Even the authors of this book need to look things up. With that in mind, this section presents examples of coding techniques that are used in almost all C++ programs. When you remember the concept but forget the syntax, turn to these pages for a refresher.

### ... Write a Class

Don't remember how to get started? No problem — here is the definition of a simple class:

![](img/54b594caaf7430c479dc1b5dd490a4e6_999_0.png)

```
#ifndef _simple_h_
#define _simple_h_
// A simple class that illustrates class definition syntax.
class Simple
{
public:
    Simple(); // Constructor
    virtual ~Simple(); // Destructor
    virtual void publicMethod(); // Public method
    int mPublicInteger; // Public data member
protected:
    int mProtectedInteger; // Protected data member
    static const int mConstant = 2; // Protected constant
    static int sStaticInt; // Protected static data member
private:
    int mPrivateInteger; // Private data member
    // Disallow assignment and pass-by-value
    Simple(const Simple& src);
    Simple& operator=(const Simple& rhs);
};
#endif
```

Note that this class definition shows what is possible. However, in your own class definitions, you should try to avoid having public data members. Instead, you should make them protected and provide public getter and setter methods. You should also try to minimize private data members, and instead opt for protected data members so that you don't prevent subclasses from using them. You can make the copy constructor and assignment operator private to prevent assignment and pass-by-value.

Next, here is the implementation, including the initialization of the static data member:

```
#include "Simple.h"
int Simple::sStaticInt = 0; // Initialize static data member.
Simple::Simple()
{
    // Implementation of constructor
}
Simple::~Simple()
{
    // Implementation of destructor
}
void Simple::publicMethod()
{
    // Implementation of public method
}
```

Code snippet from Simple\Simple.cpp

Note that with C++11, you can initialize sStaticInt within the class definition as explained in Chapter 6.

Chapters 6 and 7 provide all the details for writing your own classes.

### ... Subclass an Existing Class

To subclass, you declare a new class that is a public extension of another class. Here is the definition for a sample subclass called SubSimple:

```
#ifndef _subsimple_h_
#define _subsimple_h_
#include "Simple.h"
// A subclass of the Simple class
class SubSimple : public Simple
{
public:
    SubSimple(); // Constructor
    virtual ~SubSimple(); // Destructor
    virtual void publicMethod(); // Overridden method
    virtual void anotherMethod(); // Added method
};
#endif
```

Code snippet from Simple\SubSimple.h
