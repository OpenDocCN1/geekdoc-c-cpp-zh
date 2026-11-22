
Now, let's explore the character datatype.

## Character Type

The character datatype is used to represent a single character enclosed within single quotes. This datatype follows the Unicode character set to represent the characters that can be uniquely identified by a processor. Unicode is a standard character set that supports all the characters used in various international languages. Table 3 lists the range of all the char datatype:

| Datatype | Representation | Width (bytes) | Range |
| :--- | :--- | :--- | :--- |
| char | Character | 1 | Signed: -128 to 127<br>Unsigned: 0 to 255 |

The following code snippet shows the declaration of the character type variable:

```
char ch = 'B';
```

In the preceding code snippet, the ch variable is declared and initialized with the value B. While initializing the character type variable, you must remember to enclose the character within single quotes. The char datatype can hold one character, such as a letter, digit, or punctuation mark. These characters are stored in computer memory in form of American Standard Code for Information Interchange (ASCII) value. As the ASCII value of B is 66, the value stored in the ch variable will be 66.

![](img/f9857ae7ef08568f471b41c07cb64954_50_0.png)

After discussing character type variables, let's create a simple program to display the character value assigned to the char type variable ch. Listing 2 shows the declaration of the character type variable (you can find the CharEx.cpp file on the CD in the code/chapter 2 folder):

## Listing 2: Displaying the Character of the char Type Variable

```
#include <iostream.h>
int main()
{
    char str = 'h';
    cout << "The character stored in the str char type variable is:" <<str;
    return 0;
}
```

Output:

The character stored in the str char type variable is:h

In Listing 2, the str char type variable is declared and assigned the h character. During the execution of the code in Listing 2, the h value is displayed.

Now, let's discuss floating point type variables.

## Floating Point Types

You already know that floating point numbers are represented by the float and double datatypes. These datatypes are used to represent numbers along with decimal values. The datatypes can also have an exponent, which means 10 to the power of any number. For example, 2e2 = 2 x 10 ^ 2, where e represents 10, that is, an exponent. The exponent in the float datatype can have the maximum value of 10 ^ 38 while exponent in the double datatype can have a value of 10 ^ 308. The difference between the float and double datatypes is that the float datatype can represent a maximum of 7 digits (single precision) after the decimal, while the double datatype can represent 15 digits (double precision). Table 4 lists the characteristics of the float and double datatypes:

| Datatype | Representation | Width (bytes) | Range |
|---|---|---|---|
| float | Single precision floating point number | 4 | 3.4e +/- 38 |
| double | Double precision floating point number | 8 | 1.7e +/- 308 |

The following code snippet shows the declaration of the floating point type variable:

```
float x=3.458f;
```

In the preceding code snippet, a float type variable, x, is declared and initialized. In the same way, you can declare double type variables, as shown in the following code snippet:

```
double x, y;
```

In the preceding code snippet, the x and y variables are of the double type.

After discussing float and double datatypes, let's create a simple program to display the value of the float type variable. Listing 3 shows the declaration of the float type variable in the FloatEx.cpp file (you can find the FloatEx.cpp file on the CD in the code/chapter2 folder):

## Listing 3: Displaying the Value of the float Type Variable

```
#include <iostream.h>
int main()
{
 float num1 = 10.5;
 cout << "The value of the num1 float type variable is:" <<num1;
 return 0;
}
```

Output:

The value of the num1 float type variable is:10.5

In Listing 3, the num1 float type variable is declared and assigned the value 10.5.

Now, let's discuss the boolean datatype.

## The Boolean Datatype

Boolean type variables are the variables that are declared as boolean type and have either a true or false value. You can declare a boolean type variable by using the bool keyword. The true or false values are stored as integers 0 and 1, respectively. Listing 4 shows how to declare a boolean type variable (you can find the BooleanEx.cpp file on the CD in the code/chapter 2 folder):

## Listing 4: Using the bool Keyword

```
#include <iostream.h>
int main()
{
    bool a = true;
    cout << "The value of the a boolean type variable is: "<<a;
    return 0;
}
```

## Output:

The value of the a boolean type variable is:1

> The bool datatype is compiler specific. Therefore, it may happen when you compile the code given in Listing 4, the compiler generates error.

In Listing 4, a boolean type variable is declared and the true value has been assigned to it. Moreover, the boolean type value of the variable is displayed. Now, let's discuss the void datatype.

## The void Datatype

The void datatype is a datatype that does not return any value. For example, a void datatype used with a function specifies that the function does not return any value. It is also used with functions to represent an empty argument list. The following code snippet shows the use of the void datatype:

```
void add(void);
```

In the preceding code snippet, the add function has a void parameter, which means that any parameter is not passed to it.

When the void datatype is used with a pointer, the pointer can point to any variable that is not declared with the const or volatile keyword. A void pointer can be converted into another type of data pointer by casting the void pointer into another type to dereference a void pointer, as shown in the following code snippet:

```
void *a;
int *x;
x=a; // not valid in c++, needs to cast
x=(int *)a;
```

In the preceding code snippet, the void pointer a is dereferenced by type casting it into the int datatype.

Till now, you have learned about the primary or built-in datatypes available in C++, but this is not the end of datatypes that are used in C++. Apart from using primary datatypes, you can also use user-defined types. Let's discuss about the user-defined types in the next subsection.

## User-Defined Types

User-defined datatypes in C++ allows you to create your own datatype. Some C++ keywords, such as struct and union, are used to create the user-defined datatypes in C++. You can create the following user-defined datatypes in C++:

- Class
- Structure
- Union
- Enumeration

Let's study these user-defined datatypes in the following subsections.

## Class

A class is a user-defined datatype, which makes C++ an OOP language. A class consists of data (variables) and code (functions) that work on the data. Both the data and code are collectively called the members of a class. All the members of a class are private by default, which means that the members of a class are accessible within the same class and cannot be accessed by any other class. You can declare a class as public to allow its members to be accessible outside the class. Private and public are access specifiers that specify the scope of variables, methods, and classes.

The basic format to create a class in C++ is similar to the format for creating a structure in C language. In other words, a class in C++ is an evaluation of the structure in C. The only difference between a structure in C and a class in C++ is that a class not only contains data but also functions while a structure usually contain data members. The syntax to declare a class is as follows:

```
class class_name
{
// members of a class
};
```

In the preceding syntax,

- class: Refers to a keyword used to create a class
- class_name: Refers to the name of the class

The class name can be any logical name, which should reflect the information stored in the class. For example, a class named Invoice should contain invoice-related information. The class name Invoice now becomes a new datatype identifier, which can be used to create an instance (object) of the Invoice class.

An instance of a class is called an object, which is created by using the name of the class, and has its unique identity in a C++ program. The process to create the objects of a class is called class instantiation. When an object is created, some part of the memory is allocated to the object. The syntax to create object of a class is as follows:

```
class_name obj_name;
```

In the preceding syntax,
