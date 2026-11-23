
```cpp
int Buggy::fjord(double val)
{
    return (int)fjord(val);
}

void Buggy::turtle(int i, int j)
{
    cout << "i is " << i << ", j is " << j << endl;
}
```

Take a careful look at the code, and then consult the following improved version:

```cpp
import std; // Import the Standard Library functionality.

class Buggy final // Mark as final, or provide a virtual destructor.
{
public: // Should most likely be public.
    explicit Buggy(int param); // Constructor should be explicit.

    // Destructor not necessary as there's nothing to clean up.

    void turtle(int i, int j); // Only last parameters can have defaults.

private: // Use private by default.
    // int version won't compile. Overloaded member functions
    // cannot be distinguished by return type.
    double fjord(double val);

    int m_param; // Data member naming.
    double m_graphicDimension; // Use value semantics!
};

Buggy::Buggy(int param)
    : m_param{param} // Prefer using constructor initializer.
{
}

void Buggy::turtle(int i, int j)
{
    // Namespaces + use std::println().
    std::println("i is {}, j is {}", i, j);
}

double Buggy::fjord(double val)
{
    return val * m_param; // Changed data member name.
}
```

You should explain why you changed m_graphicDimension from a double* pointer to a double value. If you do need to use pointers, you should explain why you should never use raw pointers that represent ownership but smart pointers instead.

## CHAPTER 10: DISCOVERING INHERITANCE TECHNIQUES

Questions about inheritance usually come in the same forms as questions about classes. The interviewer might also ask you to implement a class hierarchy to show that you have worked with C++ enough to write derived classes without looking it up in a book.

### Things to Remember

- The syntax for inheritance
- The difference between private and protected from the derived class's point of view
- Member function overriding and virtual
- The difference between overloading, overriding, and hiding
- The reason why base-class destructors should be virtual
- Chained constructors
- The ins and outs of upcasting and downcasting
- The different types of casts in C++
- The principle of polymorphism
- Pure virtual member functions and abstract base classes
- Multiple inheritance
- Run-time type information (RTTI)
- Inherited constructors
- The final keyword on classes
- The override and final keywords on member functions

### Types of Questions

Many of the pitfalls in inheritance questions are related to getting the details right. When you are writing a base class, don't forget to make the member functions virtual. If you mark all member functions virtual, be prepared to justify that decision. You should be able to explain what virtual means and how it works. Also, don't forget the public keyword before the name of the parent class in the derived class definition (for example, class Derived : public Base). It's unlikely that you'll be asked to perform nonpublic inheritance during an interview.

More challenging inheritance questions have to do with the relationship between a base class and a derived class. Be sure you know how the different access levels work, especially the difference between private and protected. Remind yourself of the phenomenon known as slicing, when certain types of casts cause a class to lose its derived class information.

## CHAPTER 11: MODULES, HEADER FILES, AND MISCELLANEOUS TOPICS

This chapter is mostly focused on modules, but it also discusses header files, linkage, feature test macros for core language features, the static keyword, C-style variable-length argument lists, and preprocessor macros.

### Things to Remember

- The many uses of `static`
- What modules are and why their use is preferred over using header files
- Header file syntax and `#include`
- The concept of preprocessor macros and their disadvantages
- The use of `#define` and `#pragma once`
- The different types of linkage: no linkage, external linkage, internal linkage, and module linkage
- Why you shouldn't use C-style variable-length argument lists

### Types of Questions

Asking a candidate to define `static` is a classic C++ interview question. Because the keyword has several uses, it can be used to assess the breadth of your knowledge. You should definitely talk about `static` member functions and `static` data members and give good examples of them. You'll get extra points if you also explain `static` linkage and `static` function-local variables.

Modules are the perfect way to make code reusable and bolster clear separation of responsibilities. Be sure to know how to consume modules and how to author a basic module.

## CHAPTERS 12 AND 26: WRITING GENERIC CODE WITH TEMPLATES, AND ADVANCED TEMPLATES

As one of the most arcane parts of C++, templates are a good way for interviewers to separate the C++ novices from the pros. While most interviewers will forgive you for not remembering some of the advanced template syntax, you should go into an interview knowing the basics.

### Things to Remember

- How to use a class or function template
- How to write a simple class or function template
- The abbreviated function template syntax
- Function template argument deduction
- Class template argument deduction (CTAD)
- Alias templates and why `using` is better than `typedef`
- The ideas behind concepts, and their basic use
- What variadic templates and fold-expressions are
- The ideas behind template metaprogramming
- Type traits and what they can be used for

### Types of Questions

Many interview questions start out with a simple problem and gradually add complexity. Often, interviewers have an endless amount of complexity that they are prepared to add, and they simply want to see how far you get. For example, an interviewer might begin a problem by asking you to create a class that provides sequential access to a fixed number of ints. Next, the class will need to grow to accommodate an arbitrary number of elements. Then, it will need to work with arbitrary data types, which is where templates come in. From there, the interviewer could take the problem in a number of directions, asking you to use operator overloading to provide array-like syntax or continuing down the template path by asking you to provide a default type for the template type parameters or to put type constraints on them. However, most interviewers understand that the template syntax can be difficult and will forgive you for syntactical errors.

The interviewer might ask you high-level questions related to template metaprogramming to find out whether you have heard about it. While explaining, you could give a small example such as calculating the factorial of a number at compile time. Don't worry if the syntax is not entirely correct. As long as you explain what it is supposed to do, you should be fine.

## CHAPTER 13: DEMYSTIFYING C++ I/O

If you're interviewing for a job writing GUI applications, you probably won't get too many questions about I/O streams, because GUI applications tend to use other mechanisms for I/O. However, streams can come up in other problems, and as a standard part of C++, they are fair game as far as the interviewer is concerned.

### Things to Remember

- The definition of a stream
- Basic input and output using streams
- The concept of manipulators
- Types of streams (console, file, string, and so on)
- Error-handling techniques
- The existence of a standard filesystem API

### Types of Questions

I/O may come up in the context of any question. For example, the interviewer could ask you to read in a file containing test scores and put them in a vector. This question tests basic C++, Standard Library, and I/O skills.

## CHAPTER 14: HANDLING ERRORS

Managers sometimes shy away from hiring recent graduates or novice programmers for vital (and high-paying) jobs because it is assumed that they don't write production-quality code. You can prove
