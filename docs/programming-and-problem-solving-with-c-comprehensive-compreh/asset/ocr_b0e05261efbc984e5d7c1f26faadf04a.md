modify) private data members, then a class might provide observer functions. The TimeOfDay class has four such functions: Write, Increment, Equal, and LessThan. Because these observer functions are not intended to modify the private data, they are declared with the word const following the parameter list:
void Write() const;
bool Equal(TimeOfDay) const;
bool LessThan(TimeOfDay) const;
C++ refers to these functions as const member functions. Within the body of a const member function, a compile-time error occurs if any statement tries to modify any of the private instance variables. Although not required by the language, it is good practice to declare as const those member functions that should not modify private data within the object.

# User-Written Header Files

As you create your own user-defined data types, you will often find that a data type can be useful in more than one program. For example, suppose you are working on several programs that need an enumeration type consisting of the names of the 12 months of the year. Instead of typing the statement

```
enum Months
{
    JANUARY, FEBRUARY, MARCH, APRIL, MAY, JUNE,
    JULY, AUGUST, SEPTEMBER, OCTOBER, NOVEMBER, DECEMBER
};
```

at the beginning of every program that uses the Months type, you can put this statement into a separate file named, say, months.h. You can then use months.h just as you use system-supplied header files such as iostream and cmath. By using an #include directive, you ask the C++ preprocessor to physically insert the contents of the file into your program. (Although many C++ systems use the filename extension .h [or no extension at all] to denote header files, other systems use extensions such as .hpp or .hxx.) When you enclose the name of a header file in angle brackets, as in

```
#include <iostream>
```