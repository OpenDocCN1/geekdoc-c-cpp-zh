
```
newString str3; //initialize str3 to the empty string
newString str4; //initialize str4 to the empty string

cout << "Line 1: " << str1 << " " << str2
    << " ****" << str3 << " ****" << endl; //Line 1

if (str1 <= str2) //compare str1 and str2; Line 2
    cout << "Line 3: " << str1 << " is less "
    << "than or equal to " << str2 << endl; //Line 3
else
    cout << "Line 5: " << str2 << " is less "
    << "than " << str1 << endl; //Line 5

cout << "Line 6: Enter a string with a length "
    << "of at least 7: "; //Line 6
cin >> str1; //input str1; //Line 7
cout << endl; //Line 8

cout << "Line 9: The new value of "
    << "str1 = " << str1 << endl; //Line 9

str4 = str3 = "Birth Day"; //Line 10

cout << "Line 11: str3 = " << str3
    << ", str4 = " << str4 << endl; //Line 11

str3 = str1; //Line 12
cout << "Line 13: The new value of str3 = "
    << str3 << endl; //Line 13

str1 = "Bright Sky"; //Line 14

str3[1] = str1[5]; //Line 15
cout << "Line 16: After replacing the second "
    << "character of str3 = " << str3 << endl; //Line 16

str3[2] = str2[0]; //Line 17
cout << "Line 18: After replacing the third "
    << "character of str3 = " << str3 << endl; //Line 18

str3[5] = 'g'; //Line 19
cout << "Line 20: After replacing the sixth "
    << "character of str3 = " << str3 << endl; //Line 20

return 0;
}
```

Sample Run: In this sample run, the user input is shaded.
Line 1: Sunny Warm ****.
Line 3: Sunny is less than or equal to Warm

Line 6: Enter a string with a length of at least 7: 123456789
Line 9: The new value of str1 = 123456789
Line 11: str3 = Birth Day, str4 = Birth Day
Line 13: The new value of str3 = 123456789
Line 16: After replacing the second character of str3 = 163456789
Line 18: After replacing the third character of str3 = 16W456789
Line 20: After replacing the sixth character of str3 = 16W45g789

The preceding program works as follows. The statement in Line 1 outputs the values of str1, str2, and str3. Notice that the value of str3 is to be printed between *** and ###. Because str3 is empty, nothing is printed between *** and ###; see Line 1 in the sample run. The statements in Lines 2 through 5 compare str1 and str2 and output the result. The statement in Line 7 inputs a string with a length of at least 7 into str1, and the statement in Line 9 outputs the new value of str1. Note that in the statement (see Line 10):

```
str4 = str3 = "Birth Day";
```

Because the associativity of the assignment operator is from right to left, first the statement str3 = "Birth Day"; executes, and then the statement str4 = str3; executes. The statement in Line 11 outputs the values of str3 and str4. The statements in Lines 15, 17, and 19 use the array subscripting operator [] to individually manipulate the characters of str3. The meanings of the remaining statements are straightforward.

## Function Overloading

The previous section discussed operator overloading. Operator overloading provides the programmer with the same concise notation for user-defined data types as the operator has for built-in types. The types of parameters used with an operator determine the action to take. Similar to operator overloading, C++ allows the programmer to overload a function name. Chapter 6 introduced function overloading. For easy reference in the following discussion, let us review this concept.

Recall that a class can have more than one constructor, but all constructors of a class have the same name, which is the name of the class. This is an example of overloading a function. Further recall that overloading a function refers to having several functions with the same name but different parameter lists. The parameter list determines which function will execute.

For function overloading to work, we must give the definition of each function. The next section teaches you how to overload functions with a single code segment and leave the job of generating code for separate functions for the compiler.

## Templates

Templates are a very powerful feature of C++. They allow you to write a single code segment for a set of related functions, called a **function template**, and for a set of related classes, called a **class template**. The syntax we use for templates is:

```
template <class Type>
declaration;
```

in which Type is the name of a data type, built-in or user-defined, and declaration is either function declaration or a class declaration. In C++, template is a reserved word. The word class in the heading refers to any user-defined type or built-in type. Type is referred to as a formal parameter to the template. (Note that in the first line, template <class Type>, the keyword class can be replaced with the keyword typename.)

Similar to variables being parameters to functions, types (that is, data types) are parameters to templates.

## Function Templates

In Chapter 6, when we introduced function overloading, the function larger was overloaded to find the larger of two integers, characters, floating-point numbers, or strings. To implement the function larger, we need to write four function definitions for the data type: one for int, one for char, one for double, and one for string. However, the body of each function is similar. C++ simplifies the process of overloading functions in cases such as this by providing function templates.

The syntax of the function template is:

```
template <class Type>
function definition;
```

in which Type is referred to as a formal parameter of the template. It is used to specify the type of parameters to the function and the return type of the function and to declare variables within the function.

The statements:

```
template <class Type>
Type larger(Type x, Type y)
{
    if (x >= y)
        return x;
    else
        return y;
}
```

define the function template larger, which returns the larger of two items. In the function heading, the type of the formal parameters x and y is Type, which will be specified by the type of the actual parameters when the function is called. The statement:

```
cout << larger(5, 6) << endl;
```

is a call to the function template larger. Because 5 and 6 are of type int, the data type int is substituted for Type, and the compiler generates the appropriate code.

Note that the function template larger will work only for those data types for which the operator >= has been defined.

If we omit the body of the function in the function template definition, the function template, as usual, is the prototype.

The following example illustrates the use of function templates.

## EXAMPLE 13-9

The following program uses the function template larger to determine the larger of the two items.

```
// Template larger
#include <iostream>
#include "myString.h"
using namespace std;
template <class Type>
Type larger(Type x, Type y);
int main()
{
    cout << "Line 1: Larger of 5 and 6 = "
         << larger(5, 6) << endl;       //Line 1
    cout << "Line 2: Larger of A and B = "
         << larger('A', 'B') << endl;   //Line 2
    cout << "Line 3: Larger of 5.6 and 3.2 = "
         << larger(5.6, 3.2) << endl;   //Line 3
    newString str1 = "Hello";          //Line 4
    newString str2 = "Happy";          //Line 5
    cout << "Line 6: Larger of " << str1 << " and "
         << str2 << " = " << larger(str1, str2)
         << endl;                      //Line 6
    return 0;
}
```

```
template <class Type>
Type larger(Type x, Type y)
{
    if (x >= y)
        return x;
    else
        return y;
}
```

## Sample Run:

Line 1: Larger of 5 and 6 = 6
Line 2: Larger of A and B = B
Line 3: Larger of 5.6 and 3.2 = 5.6
Line 6: Larger of Hello and Happy = Hello

## Class Templates

Like function templates, class templates are used to write a single code segment for a set of related classes. For example, in Chapter 10, we defined a list as an ADT; our list element type was int. If the list element type changes from int to, say, char, double, or string, we need to write separate classes for each element type. For the most part, the operations on the list and the algorithms to implement those operations remain the same. Using class templates, we can create a generic class listType, and the compiler can generate the appropriate source code for a specific implementation.

The syntax we use for a class template is:

```
template <class Type>
class declaration
```

Class templates are called parameterized types because, based on the parameter type, a specific class is generated.

The following statements define listType to be a class template:

```
template <class elemType>
class listType
{
public:
bool isEmpty() const;
//Function to determine whether the list is empty.
//Postcondition: Returns true if the list is empty,
// otherwise it returns false.
//
bool isFull() const;
//Function to determine whether the list is full.
//Postcondition: Returns true if the list is full,
// otherwise it returns false.
//
bool search(const elemType& searchItem) const;
//Function to search the list for searchItem.
//Postcondition: Returns true if searchItem
// is found in the list, and
// false otherwise.
//
```
