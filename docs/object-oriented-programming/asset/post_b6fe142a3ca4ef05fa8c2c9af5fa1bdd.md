
- class_name: Refers to the class name

- obj_name: Refers to the name of the object that you want to create

You can also create multiple objects of a class in a single statement by using the following syntax:

```
class_name obj_name1, obj_name2, obj_name3;
```

Objects can also be created by placing the name of the objects just after the class definition:

```
class class_name
{
    // data and code
} obj_name, obj_name1;
```

In this way, you have learned how to create objects in C++. Now, let's discuss structures in the next subsection.

## Structure

In C++, a structure is a user-defined datatype that allows you to define a data construct, which helps to store the variables of different datatypes. For example, suppose you want to store the first character of the name as well as the age of a person. For this, you can create your own data structure using structures in C++. These data structures are used to create new datatypes to declare variables.

In the following code snippet, a structure named person is created:

```
struct person
{
    char first_name;
    int age;
};
```

In the preceding code snippet, the person structure is defined containing char and int type variables. Now, the following code snippet shows how a structure is used as a datatype to declare variables:

```
#include <iostream.h>
int main()
{
    struct person
    {
        char first_name;
        int age;
    };
    person ralph;
    .
    .
}
```

In the preceding code snippet, ralph is a variable name whose datatype is person. You can access the members of a structure by using the dot (.) notation. Listing 5 shows the use of the () notation to access the members of a structure (you can find the STRUCTEX.CPP file on the CD in the code/chapter 2 folder):

## Listing 5: Storing and Displaying Data in a Structure

```
#include <iostream.h>
int main()
{
    struct person
    {
        char first_name;
        int age;
    };
    person ralph;
    ralph.first_name = 'R';
    ralph.age = 39;
    cout << "The first character of person's name is " <<
    ralph.first_name << endl;
    cout << "The age of the person is " << ralph.age << endl;
    return 0;
}
```

Output:

The first character of person's name is R
The age of the person is 39

In Listing 5, the first character and age values are assigned in the person data structure. Then, these values are accessed and displayed.
Using this construct, you can create your own advanced data structures and treat them
almost as you would use a simple data structure.
Let's discuss about the Union user-defined datatype in the next subsection.

## Union

Union is also a user-defined datatype that helps you create a new data construct in which all
members share the same memory location. Its declaration is syntactically similar to structures.
The following code snippet shows the use of the union keyword:

```
union one_union
{
    double double_variable;
    double double_variable2;
};
```

In the preceding code snippet, a union named one_union with two double variables,
double_variable and double_variable2, are declared. The following code snippet shows how to
create the union1 variable of the one_union type:

```
#include <iostream.h>
int main()
{
    union one_union
    {
        double double_variable;
        double double_variable2;
    };
    one_union union1;
    union1.double_variable = 3.14159;
    .
    .
    .
}
```

In the preceding code snippet, you create a variable, union1, of the one_union type and initialize double_variable of the union1 with the value 3.14159. In the one_union union, two variables, double_variable and double_variable2, are declared. Now, when these variables are accessed by using the union1 variable, both the union1.double_variable and union1.double_variable2 variables point to the same data in the memory. Listing 6 provides the code to access and display the values of the union1.double_variable and union1.double_variable2 variables in the UnionEx.cpp file (you can find the UnionEx.cpp file on the CD in the code/chapter 2 folder):

## Listing 6: Using Union

```
#include <iostream.h>
int main()
{
    union one_union
    {
        double double_variable;
        double double_variable2;
    };
    one_union union1;
    union1.double_variable = 3.14159;
    cout << "union1.double_variable = " << union1.double_variable << endl;
    cout << "union1.double_variable2 = " << union1.double_variable2 << endl;
    return 0;
}
```

Output:
union1.double_variable = 3.14159
union1.double_variable2 = 3.14159

You can see in the output of Listing 6 that both the double_variable and double_variable2 of the union points to same data in memory. As the members of a union point to the same location in memory, modifications in the value of one union member affect the other members also.

Let's discuss about the enumeration user-defined datatype in the next subsection.

## Enumeration

An enumeration consists of a set of named integer constants. It allows you to name the values that a variable can take. For example, suppose you want to work with the days of the week (Sunday, Monday, Tuesday, and so on), but you do not want to refer to them with integers, such as 0, 1, 2, but instead give them real names. You can do so with the help of enumeration. The following code snippet declares an enum day that contains a set of symbolic names:

```
enum day
{
    Sunday,
    Monday,
    Tuesday,
    Wednesday,
    Thursday,
    Friday,
    Saturday
};
```

Now, when you create a variable of the day type, you can assign it values from the list of possible values specified by you, as shown in the following code snippet:

```
#include <iostream.h>
int main()
{
    enum day {
        Sunday,
        Monday,
        Tuesday,
        Wednesday,
        Thursday,
        Friday,
        Saturday
    };
    enum day today = Friday;
    .
    .
    .
}
```

In the preceding code snippet, the today variable of type day (representing an enum) is declared and initialized. The today variable can be used in the same way as you do other variables, with the understanding that it holds values from the enumeration instead of, say, double or floating point numbers. Listing 7 helps you to understand the use of the enumeration datatype in the EnumEx.cpp file (you can find the EnumEx.cpp file on the CD in the code/chapter 2 folder):

## Listing 7: Using Enumerations

```
#include <iostream.h>
int main()
{
    enum day {
        Sunday,
        Monday,
        Tuesday,
        Wednesday,
        Thursday,
        Friday,
        Saturday
    };
    enum day today = Friday;
    if (today == Friday)
    {
        cout << "Today is Friday " << endl;
    }
    return 0;
}
```

Output:

Today is Friday

In Listing 7, you use Friday in place of its number, but internally C++ uses numbers for the member so in an enumeration. For example, Sunday is given the integer value 0, Monday integer 1, and so on. However, you can specify numbers for the members of an enumeration yourself, as shown in the following code snippet:

```
enum day
{
    Sunday,
    Monday,
    Tuesday=5,
    Wednesday,
    Thursday,
    Friday,
    Saturday
};
```

In the preceding code snippet, you can see that no value is assigned to the name of days (enumeration members), except the enumeration member Tuesday. The value assigned to the enumeration member Tuesday is 5. The compiler starts assigning values to the enumeration members in increasing order, starting with 0 for Sunday. The values assigned to the members changes from Tuesday, which means that the compiler assigns values to the enumeration members after Tuesday based on the value of the enumeration Tuesday. This is the reason the compiler assigns 0 to Sunday, 1 to Monday, 5 to Tuesday, 6 to Wednesday, 7 to Thursday, 8 to Friday, and 9 to Saturday.

Let's learn about the derived datatypes in the next subsections.

## Derived Datatypes

Datatypes that are created from existing datatypes are known as derived datatypes. The following are the derived datatypes available in C++:

- Arrays
- Pointers

Let's discuss about the derived datatypes in the following subsections.

## Arrays

An array is a collection of data storage locations, each of which holds the same type of data. Now the question arises, why do you need this kind of complex structure to store data? There can be a situation where you need to store similar type of values for a large number of data items. Primitive datatypes are fine as long as they are used for storing single data, but what if the data to be stored are more complex? For example, suppose that you want to store the names of 50 students. You can do this by declaring 50 variables, each storing a name. However, this is not the correct approach. Imagine writing 50 statements just to store the names of the students. The solution to this problem lies in using arrays. With arrays, you can declare a single variable that is capable of storing all these 50 names. The advantage of using arrays is that they simplify programming by replacing several statements with just one or two statements. The syntax to declare an array in C++ is as follows:

```
datatype array_name[array_size];
```

In the preceding syntax,

- **datatype**: Refers to a legal C++ datatype
- **array_name**: Refers to any identifier used to identify an array
- **array_size**: Refers to an integer value, which represents the total number of elements an array can store

The code snippet to declare an array is as follows:

```
int item[10];
```

In the preceding code snippet, the item array of the int type is declared. This array can store a maximum of 10 elements. Let's learn about the pointer user-defined type in the next section.

## Pointer

A pointer in C++ is defined as a variable that stores the memory address of another variable. A pointer is similar to other variables in C++ and needs to be declared before it can be used. Pointers are declared in the same way as other variables. A pointer stores the address of specific datatypes, such as int, char, and float. The syntax to declare a pointer is as follows:

```
datatype *point_name;
```

In the preceding syntax,

- **datatype**: Refers to any legal primary C++ datatype or user-defined datatype.
- **point_name**: Refers to any variable name. The * informs the compiler that the variable point_name is a pointer variable.

Now, you are well-aware with the datatypes available in C++, let's discuss about the variables, which are declared using the datatypes, in the next subsection.

## Variables

A variable is an identifier used to store or represent some specific type of information within a program. In other words, a variable is a constant whose value may change in the program. A
