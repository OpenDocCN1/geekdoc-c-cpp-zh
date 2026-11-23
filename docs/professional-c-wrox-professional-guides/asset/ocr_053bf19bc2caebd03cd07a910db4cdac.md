+   - Reading from a file
+   - Writing to a file
+   - Defining a template class

The second part of this chapter focuses on higher-level techniques that build upon C++ language features. These techniques offer a better way to accomplish everyday programming tasks. Topics include:

+   - The double dispatch technique
+   - Mix-in classes

This chapter concludes with an introduction to frameworks, a coding technique that greatly eases the development of large applications.

# "I CAN NEVER REMEMBER HOW TO ..."

Chapter 1 compares the size of the C standard to the size of the C++ standard. It is possible, and somewhat common, for a C programmer to memorize the entire C language. The keywords are few, the language features are minimal, and the behaviors are well defined. This is not the case with C++. Even the authors of this book need to look things up. With that in mind, this section presents examples of coding techniques that are used in almost all C++ programs. When you remember the concept but forget the syntax, turn to these pages for a refresher.

# ... Write a Class

Don't remember how to get started? No problem — here is the definition of a simple class:

![](bbox=[0.055, 0.602, 0.085, 0.642])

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