static member functions, allowing them to access the correct object's data members and non-static member functions. We motivate the need for static class members and show how to use them in your own classes.

# 9.2 Time Class Case Study

Our first example creates class Time and tests the class. We demonstrate an important C++ software engineering concept—using an include guard in headers to prevent the code in the header from being included into the same source code file more than once. Since a class can be defined only once, using such preprocessing directives prevents multiple-definition errors.

# *Time Class Definition*

The class definition (Fig. 9.1) contains prototypes (lines 13–16) for member functions Time, setTime, printUniversal and printStandard, and includes private unsigned int members hour, minute and second (lines 18–20). Class Time's private data members can be accessed only by its member functions. Chapter 11 introduces a third access specifier, protected, as we study inheritance and the part it plays in object-oriented programming.

> **Good Programming Practice 9.1**
> For clarity and readability, use each access specifier only once in a class definition. Place public members first, where they're easy to locate.

> **Software Engineering Observation 9.1**
> Each member of a class should have private visibility unless it can be proven that the element needs public visibility. This is another example of the principle of least privilege.

```
// Fig. 9.1: Time.h
// Time class definition.
// Member functions are defined in Time.cpp

// prevent multiple inclusions of header
#ifndef TIME_H
#define TIME_H

// Time class definition
class Time
{
   public:
      Time(); // constructor
      void setTime( int, int, ); // set hour, minute and second
      void printUniversal() const; // print time in universal-time format
      void printStandard() const; // print time in standard-time format

   private:
      unsigned int hour; // 0 - 23 (24-hour clock format)
      unsigned int minute; // 0 - 59
      unsigned int second; // 0 - 59
}; // end class Time

#endif
```

Fig. 9.1 | Time class definition.