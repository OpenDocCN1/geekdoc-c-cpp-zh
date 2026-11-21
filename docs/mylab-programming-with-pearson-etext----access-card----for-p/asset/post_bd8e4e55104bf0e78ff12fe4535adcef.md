
at which it is to throw an exception. The main function prompts for and receives input that specifies the calling depth (level) at which an exception will be thrown. The main function then calls the first function. The main function catches the exception and displays the level at which the exception was thrown. Don't forget the case where the depth is 0, where main must both throw and catch the exception.

(Hints: You could use 10 different functions or 10 copies of the same function that call one another, but don't. Rather, for compact code, use a main function that calls another function that calls itself recursively. Suppose you do this; is the restriction on the calling depth necessary? This can be done without giving the function any additional arguments, but if you cannot do it that way, try adding an additional argument to the function.)

- 7. Programming Project 7 in Chapter 9 described a technique to emulate a two-dimensional array with wrapper functions around a one-dimensional array. If the indices of a desired entry in the two-dimensional array were invalid (for example, out of range), you were asked to print an error message and exit the program. Modify this program (or do it for the first time) to instead throw an ArrayOutOfRangeError exception if either the row or column indices are invalid. Your program should define the ArrayOutOfRangeError exception class.

## 17.1 TEMPLATES FOR ALGORITHM ABSTRACTION
- Templates for Functions 927
- Pitfall: Compiler Complications 931
- Programming Example: A Generic Sorting Function 933
- Programming Tip: How to Define Templates 937
- Pitfall: Using a Template with an Inappropriate Type 938

## 17.2 TEMPLATES FOR DATA ABSTRACTION
- Syntax for Class Templates 939
- Programming Example: An Array Class 942

![](img/5a11fc34633840a56950175c34ea4b9c_956_0.png)

> All men are mortal.
> Aristotle is a man.
> Therefore, Aristotle is mortal.
> All X's are Y.
> Z is an X.
> Therefore, Z is Y.
> All cats are mischievous.
> Garfield is a cat.
> Therefore, Garfield is mischievous.
> A SHORT LESSON ON SYLLOGISMS

## INTRODUCTION

This chapter discusses C++ templates. Templates allow you to define functions and classes that have parameters for type names. This will allow you to design functions that can be used with arguments of different types and to define classes that are much more general than those you have seen before this chapter.

## PREREQUISITES

Section 17.1 uses material from Chapters 2 through 5 and Sections 7.1, 7.2, and 7.3 of Chapter 7. It does not use any material on classes. Section 17.2 uses material from Chapters 2 through 7 and 10 through 12.

## 17.1 TEMPLATES FOR ALGORITHM ABSTRACTION

Many of our previous C++ function definitions have an underlying algorithm that is much more general than the algorithm we gave in the function definition. For example, consider the function swap_values, which we first discussed in Chapter 5. For reference, we now repeat the function definition:

```
void swap_values(int& variable1, int& variable2)
{
    int temp;
    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}
```

Notice that the function swap_values applies only to variables of type int. Yet the algorithm given in the function body could just as well be used to swap the values in two variables of type char. If we want to also use the function swap_values with variables of type char, we can overload the function name by adding the following definition:

```
void swap_values(char& variable1, char& variable2)
{
    char temp;
    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}
```

But there is something inefficient and unsatisfying about these two definitions of the swap_values function: They are almost identical. The only difference is that one definition uses the type int in three places and the other uses the type char in the same three places. Proceeding in this way, if we wanted to have the function swap_values apply to pairs of variables of type double, we would have to write a third almost identical function definition. If we wanted to apply swap_values to still more types, the number of almost identical function definitions would be even larger. This would require a good deal of typing and would clutter up our code with lots of definitions that look identical. We should be able to say that the following function definition applies to variables of any type:

```
void swap_values(Type_Of_The_Variables& variable1,
                 Type_Of_The_Variables& variable2)
{
    Type_Of_The_Variables temp;
    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}
```

As we will see, something like this is possible. We can define one function that applies to all types of variables, although the syntax is a bit different from what we have shown above. That syntax is described in the next subsection.

### Templates for Functions

Display 17.1 shows a C++ template for the function swap_values. This function template allows you to swap the values of any two variables, of any type, as long as the two variables have the same type. The definition and the function declaration begin with the line

```
template<class T>
```

This is often called the template prefix, and it tells the compiler that the definition or function declaration that follows is a template and that T is a type parameter. In this context, the word class actually means type. As we will see, the type parameter T can be replaced by any type, whether the type is a class or not. Within the body of the function definition, the type parameter T is used just like any other type.

The function template definition is, in effect, a large collection of function definitions. For the function template for swap_values shown in Display 17.1, there is, in effect, one function definition for each possible type name T. Each of these definitions is obtained by replacing the type parameter T with a type name. For example, the function definition that follows is obtained by replacing T with the type name double.

```
void swap_values(double& variable1, double& variable2)
{
    double temp;
    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}
```

A template overloads the function name

Another definition for swap_values is obtained by replacing the type parameter T in the function template with the type name int. Yet another definition is obtained by replacing the type parameter T with char. The one function template shown in Display 17.1 overloads the function name swap_values so that there is a slightly different function definition for every possible type.

The compiler will not literally produce definitions for every possible type for the function name swap_values, but it will behave exactly as if it had produced all those function definitions. A separate definition will be produced for each different type for which you use the template, but not for any types you do not use. Only one definition is generated for a single type regardless of the number of times you use the template for that type. Notice that the function swap_values is called twice in Display 17.1: One time the arguments are of type int and the other time the arguments are of type char.

Consider the following function call from Display 17.1:

```
swap_values(integer1, integer2);
```

When the C++ compiler gets to this function call, it notices the types of the arguments—in this case int—and then it uses the template to produce a function definition with the type parameter T replaced with the type name int. Similarly, when the compiler sees the function call

```
swap_values(symbol1, symbol2);
```

### DISPLAY 17.1 A Function Template

```
//Program to demonstrate a function template.
#include <iostream>
using namespace std;
//Interchanges the values of variable1 and variable2.
template<class T>
void swap_values(T& variable1, T& variable2)
{
    T temp;
    temp = variable1;
    variable1 = variable2;
    variable2 = temp;
}
int main( )
{
    int integer1 = 1, integer2 = 2;
    cout << "Original integer values are "
         << integer1 << " " << integer2 << endl;
    swap_values(integer1, integer2);
    cout << "Swapped integer values are "
         << integer1 << " " << integer2 << endl;
    char symbol1 = 'A', symbol2 = 'B';
    cout << "Original character values are "
         << symbol1 << " " << symbol2 << endl;
    swap_values(symbol1, symbol2);
    cout << "Swapped character values are "
         << symbol1 << " " << symbol2 << endl;
    return 0;
}
```

### Output

Original integer values are 1 2
Swapped integer values are 2 1
Original character values are A B
Swapped character values are B A

it notices the types of the arguments—in this case char—and then it uses the template to produce a function definition with the type parameter T replaced with the type name char.

Notice that you need not do anything special when you call a function that is defined with a function template; you call it just as you would any

Calling a function template
