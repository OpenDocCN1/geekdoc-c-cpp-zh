
## INTRODUCING THE SPREADSHEET EXAMPLE

Both this chapter and the next present a runnable example of a simple spreadsheet application. A spreadsheet is a two-dimensional grid of “cells,” and each cell contains a number or a string. Professional spreadsheets such as Microsoft Excel provide the ability to perform mathematical operations, such as calculating the sum of the values of a set of cells. The spreadsheet example in these chapters does not attempt to challenge Microsoft in the marketplace, but it is useful for illustrating the issues of classes and objects.

The spreadsheet application uses two basic classes: `Spreadsheet` and `SpreadsheetCell`. Each `Spreadsheet` object contains `SpreadsheetCell` objects. In addition, a `SpreadsheetApplication` class manages a collection of `Spreadsheets`. This chapter focuses on the `SpreadsheetCell` class. Chapter 9, “Mastering Classes and Objects,” develops the `Spreadsheet` and `SpreadsheetApplication` classes.

> NOTE This chapter shows several different versions of the SpreadsheetCell class in order to introduce concepts gradually. Thus, the various attempts at the class throughout the chapter do not always illustrate the “best” way to do every aspect of class writing. In particular, the early examples omit important features that would normally be included but have not yet been introduced. You can download the final version of the class as described in the beginning of this chapter.

## WRITING CLASSES

When you write a class, you specify the behaviors, or member functions, that will apply to objects of that class, and you specify the properties, or data members, that each object will contain.

There are two components in the process of writing classes: defining the classes themselves and defining their member functions.

### Class Definitions

Here is a first attempt at a simple `SpreadsheetCell` class in a `spreadsheet_cell` module, in which each cell can store only a single number:

```cpp
export module spreadsheet_cell;

export class SpreadsheetCell
{
    public:
        void setValue(double value);
        double getValue() const;
    private:
        double m_value;
};
```

As described in Chapter 1, the first line specifies that this is the definition of a module named spreadsheet_cell. Every class definition begins with the keyword class followed by the name of the class. If the class is defined in a module and the class must become visible to clients importing the module, then the class keyword is prefixed with export. A class definition is a declaration and ends with a semicolon.

Class definitions usually go in a file named after the class. For example, the SpreadsheetCell class definition is put in a file called SpreadsheetCell.cppm. Some compilers require the use of a specific extension; others allow you to choose any extension.

### Class Members

A class can have several members. A member can be a member function (which in turn is a function, constructor, or destructor), a member variable (also called a data member), member enumerations, type aliases, nested classes, and so on.

The two lines that look like function prototypes declare the member functions that this class supports:

```cpp
void setValue(double value);
double getValue() const;
```

Chapter 1 points out that it is always a good idea to declare member functions that do not change the object as const, like the getValue() member function.

The line that looks like a variable declaration declares the data member for this class:

```cpp
double m_value;
```

A class defines the member functions and data members that apply. They apply only to a specific instance of the class, which is an object. The only exceptions to this rule are static members, which are explained in Chapter 9. Classes define concepts; objects contain real bits. So, each object contains its own value for the m_value data member. The implementation of the member functions is shared across all objects. Classes can contain any number of member functions and data members. You cannot give a data member the same name as a member function.

### Access Control

Every member in a class is subject to one of three access specifiers: public, private, or protected. The protected access specifier is explained in the context of inheritance in Chapter 10, “Discovering Inheritance Techniques.” An access specifier applies to all member declarations that follow it, until the next access specifier. In the SpreadsheetCell class, the setValue() and getValue() member functions have public access, while the m_value data member has private access.

The default access specifier for classes is private: all member declarations before the first access specifier have the private access specification. For example, moving the public access specifier to after the setValue() member function declaration gives the setValue() member function private access instead of public:

```cpp
export class SpreadsheetCell
{
    void setValue(double value); // now has private access
public:
    double getValue() const;
private:
    double m_value;
};
```

In C++, a struct can have member functions just like a class. In fact, there is only one difference: for a struct, the default access specifier is public, while it's private for a class.

For example, the SpreadsheetCell class could be rewritten using a struct as follows:

```cpp
export struct SpreadsheetCell
{
    void setValue(double value);
    double getValue() const;
private:
    double m_value;
};
```

However, it's unconventional to do so. A struct is usually used only if you just need a collection of publicly accessible data members and no member functions. The following is an example of such a simple struct to store 2-D point coordinates:

```cpp
export struct Point
{
    double x;
    double y;
};
```

### Order of Declarations

You can declare your members and access control specifiers in any order: C++ does not impose any restrictions, such as member functions before data members or public before private. Additionally, you can repeat access specifiers. For example, the SpreadsheetCell definition could look like this:

```cpp
export class SpreadsheetCell
{
public:
    void setValue(double value);
private:
    double m_value;
public:
    double getValue() const;
};
```

However, for clarity it is a good idea to group declarations based on their access specifier and to group member functions and data members within those declarations.

### In-Class Member Initializers

Data members can be initialized directly in the class definition. For example, the SpreadsheetCell class can, by default, initialize m_value to 0 directly in the class definition as follows:

```cpp
export class SpreadsheetCell
{
// Remainder of the class definition omitted for brevity
private:
    double m_value { 0 };
};
```

> NOTE It is recommended to always initialize data members of a class.

### Defining Member Functions

The preceding definition for the SpreadsheetCell class is enough for you to create objects of the class. However, if you try to call the setValue() or getValue() member function, your linker will complain that those member functions are not defined. That's because these member functions only have prototypes so far, but no implementations yet. Usually, a class definition goes in a module interface file or in a module implementation file. For the member function definitions, you have a choice: they can go in the module interface file or in a module implementation file.

Here is the SpreadsheetCell class with in-class member function implementations:

```cpp
export module Spreadsheet_cell;

export class SpreadsheetCell
{
    public:
        void setValue(double value) { m_value = value; }
        double getValue() const { return m_value; }

    private:
        double m_value { 0 };
};
```

Unlike with header files, with C++ modules there is no harm in putting member function definitions in module interface files. This is discussed in more detail in Chapter 11, “Modules, Header Files, and Miscellaneous Topics.” However, this book often puts member function definitions in module implementation files, in the interest of keeping module interface files clean and without any implementation details.

The first line of a module implementation file specifies which module the implementations are for. Here are the definitions for the two member functions of the SpreadsheetCell class in the spreadsheet_cell module:

```cpp
module spreadsheet_cell;

void SpreadsheetCell::setValue(double value)
{
```
