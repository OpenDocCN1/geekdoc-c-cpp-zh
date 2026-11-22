
The syntax of its usage is as follows:

```
#pragma name
```

where name refers to a kind of instruction to the compiler supported by the C++ implementation. The name can vary from one C++ implementation to another. If a particular name is not supported by a C++ implementation, it is simply ignored. Some examples of #pragma directives include

```
#pragma startup <function name>
```

which indicates that the function identified by the function name is to be executed before the main().

```
#pragma exit <function name>
```

which indicates that the function identified by the function name is to be executed after the program terminates.

```
#pragma argsused
```

which suppresses the error message "parameter not used" in case parameters are not used within the functions.

### 12.5.2 The #line Directive

The #line directive informs the line number of the next line in the current source file. The syntax of the directive is as follows:

```
#line constant "source_file"
```

### EXAMPLE

```
#line 5 "fact.cpp"
```

## SUMMARY

- The preprocessor directives are the instructions to the C++ preprocessor to carry out operations like inclusion of header files (#include), definition of macros (#define).
- We can even define macros with arguments.
- Macros increase the degree of readability and the ease of modifiability of programs.
- Conditional compilation directives enable us to selectively compile sections of code depending on the requirement so that the programs become portable.
- The ANSI additions include the stringizing operator #, which converts an argument into a string; the token pasting operator ##, which merges two tokens into a single token; the #error directive, which terminates the compilation process itself on encountering an error (like unavailability of a macro); the #pragma directive, which can be used for various purposes like executing a function before the main() or executing a function after the main() and suppressing the error message "Arguments not used" in case the arguments are not used in a function etc.

## REVIEW QUESTIONS

- 12.1 What is the role of preprocessor during compilation?
- 12.2 What are preprocessor directives?
- 12.3 Mention the need for #define.
- 12.4 What is the need for #include?
- 12.5 Define a macro.
- 12.6 Why do we need macros with arguments?
- 12.7 Differentiate between functions and macros.
- 12.8 Explain the concept of nesting of macros.
- 12.9 What is the need for conditional compilation?
- 12.10 Explain conditional compilation related directives.

### True or False Questions

- 12.1 Macro is a symbolic name assigned to a segment of text-expression.
- 12.2 Macros can be defined with arguments.
- 12.3 There can be a space or tab space between # and define.
- 12.4 The symbol # can appear in any column.
- 12.5 Macros can be multi-line.
- 12.6 A macro with arguments is just like a function with the same arguments.

## PROGRAMMING EXERCISES

- 12.1 Write a program to find the maximum of two numbers using a macro.
- 12.2 Write a program to find the smallest of three numbers using the concept of nesting of macro calls. (Use a macro to find the maximum of two numbers)
- 12.3 Define a macro by name RECT with two arguments length and breadth. Write a program to find the area of a rectangle for the given values of length and breadth.
- 12.4 Define a macro by name SI with three parameters p, t and r (Principal amount, t-Time period, r-Rate). Write a program to find the simple interest for two sets of values of p, t and r using the macro.
- 12.5 Define a macro by name SWAP with two arguments a and b which swaps the arguments and write a program to call the macro.
- 12.6 Write a program to illustrate conditional compilation.

## Chapter 13 Classes and Objects

### 13.1 Introduction

We discussed the structure concept at length earlier and we used the concept of structure to logically group data items, which may or may not be of different types. One more important feature supported by the concept of structures, which was not mentioned earlier, is that we can even have functions as members within them. The functions defined within the structure are called the **member functions** of the structure. The member functions are to perform the required manipulations over the member data of the structure.

The syntax of the structure template is as follows:

```
struct tag-name
{
    member-data declaration;
    member-functions definition
};
```

### EXAMPLE

```
struct emp
{
    int empno;
    char name[20];
    float salary;
    void get()
    {
        cin >> empno >> name >> salary;
    }
    void display()
    {
        cout << empno << name << salary;
    }
};
```

In this example, the structure emp has two member functions get( ) and display( ). The purpose of the function get( ) is to accept the member data values and that of the display( ) is to display the member-data values of the variables of the structure type.

Let us now declare a variable of emp type

```
emp e;
```

Here e comes with the member data empno, name and salary. Now, we can accept the values of the member-data using the member function get( ) with the function call e.get( ); and the values are displayed using the member function display( ) with the function call e.display( ); Note that the member functions get( ) and display( ) cannot be called by themselves. They have to be invoked with a variable of emp type.

### Program 13.1 To Illustrate the Concept of Structure

```
#include <iostream.h>
#include <iomanip.h>

struct emp
{
   int empno;
   char name[20];
   float salary;

   void get(void)
   {
      cin >> empno >> name >> salary;
   }

   void display(void)
   {
      cout << setw(6) << empno << setw(12) << name << setw(8)
           << salary << "\n";
   }
};

int main(void)
{
   emp e;
   cout << "Enter empno, Name and Salary \n";
   e.get();
   cout << "Details of the employee \n";
   e.display();

   return 0;
}
```

```
Input-Output:
Enter empno, Name and Salary
121
Kishan
45000
Details of the employee
121 Kishan 45000
```

### 13.2 Class Definition and Access Specifiers (Private, Public)

Class is defined to be a group of data items and functions, which perform manipulations over the data items. An object is defined to be an instance of a class. The syntax of defining the class is as follows:

```
class tagname
{
  private:
    member data
    member functions
  public:
    member data
    member functions
};
```

class is the keyword. The tagname is any user-defined name (Valid C++ identifier). private is another keyword which indicates that the members declared under it are not accessible outside the class. The keyword public is to indicate that the members declared under it are accessible even outside the class also. The class definition looks similar to that of a structure. There is no substantial syntactical difference between them. The only difference is that the members of a structure are public by default and those in a class are private by default. If the keywords private and public are used explicitly in both of them, they can be used interchangeably. But for the sake of brevity, we use structure when we need to deal with only data items and use classes when we need to deal with both data items and functions.

The class definition allows the member functions also under the private section and member data under the public section. In the normal situations the member data are declared under private and the member functions are declared under the keyword public. Declaring member data under private access specifier ensures that the data are accessible only by the member functions of the class. No other functions (including main() ) can access the member data of the class. The ability to shield the member data of a class from outside functions leads to data hiding and thus provides security to the data members. One of the important features of OOPs concept. Each object of a class will have its own copy of member data and it can invoke the member functions of the class, which are readily available, to perform operations over the data. So each object gets both data and functions encapsulated into it. The phenomenon is called data encapsulation.
