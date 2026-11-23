
You can use `typedef` to define an alias for any type name or definition. For example, the following defines the type name Kilometers to mean the same thing as the type name `double`:

```
typedef double Kilometers;
```

Once you have given this type definition, you can define a variable of type `double` as follows:

```
Kilometers distance;
```

Renaming existing types this way can occasionally be useful. However, our main use of `typedef` will be to define types for pointer variables.

There are two advantages to using defined pointer type names, such as IntPtr defined earlier. First, it avoids the mistake of omitting an asterisk. Remember, if you intend p1 and p2 to be pointers, then the following is a mistake:

```
int *p1, p2;
```

Since the * was omitted from the p2, the variable p2 is just an ordinary `int` variable, not a pointer variable. If you get confused and place the * on the `int`, the problem is the same but is more difficult to notice. C++ allows you to place the * on the type name, such as `int`, so that the following is legal:

```
int* p1, p2;
```

Although this line is legal, it is misleading. It looks like both p1 and p2 are pointer variables, but in fact only p1 is a pointer variable; p2 is an ordinary `int` variable. As far as the C++ compiler is concerned, the * that is attached to the identifier `int` may as well be attached to the identifier p1. One correct way to declare both p1 and p2 to be pointer variables is

```
int *p1, *p2;
```

An easier and less error-prone way to declare both p1 and p2 to be pointer variables is to use the defined type name IntPtr as follows:

```
IntPtr p1, p2;
```

The second advantage of using a defined pointer type, such as IntPtr, is seen when you define a function with a call-by-reference parameter for a pointer variable. Without the defined pointer type name, you would need to include both an * and an & in the function declaration for the function, and the details can get confusing. If you use a type name for the pointer type, then a call-by-reference parameter for a pointer type involves no complications. You define a call-by-reference parameter for a defined pointer type just like you define any other call-by-reference parameter. Here's a sample:

```
void sample_function(IntPtr& pointer_variable);
```

## Type Definitions

You can assign a name to a type definition and then use the type name to declare variables. This is done with the keyword `typedef`. These type definitions are normally placed outside of the body of the main part of your program (and outside the body of other functions) . We will use type definitions to define names for pointer types, as shown in the example below.

## SYNTAX

```
typedef Known_Type_Definition New_Type_Name;
```

## EXAMPLE

```
typedef int* IntPtr;
```

The type name IntPtr can then be used to declare pointers to dynamic variables of type `int`, as in the following:

```
IntPtr pointer1, pointer2;
```

## SELF-TEST EXERCISES

- 6. Suppose a dynamic variable were created as follows:

```
char *p;
p = new char;
```

Assuming that the value of the pointer variable p has not changed (so it still points to the same dynamic variable), how can you destroy this new dynamic variable and return the memory it uses to the freestore so that the memory can be reused to create new dynamic variables?

- 7. Write a definition for a type called NumberPtr that will be the type for pointer variables that hold pointers to dynamic variables of type int. Also, write a declaration for a pointer variable called my_point that is of type NumberPtr.

- 8. Describe the action of the new operator. What does the operator new return?

## 9.2 DYNAMIC ARRAYS

In this section you will see that array variables are actually pointer variables. You will also find out how to write programs with dynamic arrays. A dynamic array is an array whose size is not specified when you write the program, but is determined while the program is running.

## Array Variables and Pointer Variables

In Chapter 7 we described how arrays are kept in memory. At that point we had not learned about pointers, so we discussed arrays in terms of memory addresses. But, a memory address is a pointer. So, in C++ an array variable is actually a pointer variable that points to the first indexed variable of the array. Given the following two variable declarations, p and a are the same kind of variable:

```
int a[10];
typedef int* IntPtr;
IntPtr p;
```

The fact that a and p are the same kind of variable is illustrated in Display 9.4. Since a is a pointer that points to a variable of type int (namely the variable a[0]), the value of a can be assigned to the pointer variable p as follows:

```
p = a;
```

After this assignment, p points to the same memory location that a points to. So, p[0], p[1], ... p[9] refer to the indexed variables a[0], a[1], ... a[9]. The square bracket notation you have been using for arrays applies to pointer variables as long as the pointer variable points to an array in memory. After this assignment, you can treat the identifier p as if it were an array identifier. You can also treat the identifier a as if it were a pointer variable, but there is one important reservation. You cannot change the pointer value in an array variable, such as a. You might be tempted to think the following is legal, but it is not:

```
IntPtr p2;
...//p2 is given some pointer value.
a = p2; //ILLEGAL. You cannot assign a different address to a.
```

Display 9.5 illustrates the working of the program in Display 9.4. As in Display 9.3, variables are represented as boxes and the value of the variable is written inside the box. An arrow indicates a pointer or reference to another memory location, in this case, the first element of the array.

## DISPLAY 9.4 Arrays and Pointer Variables

```
//Program to demonstrate that an array variable is a kind of pointer variable.
#include <iostream>
using namespace std;

typedef int* IntPtr;

int main( )
{
    IntPtr p;
    int a[10];
    int index;
    for (index = 0; index < 10; index++)
        a[index] = index;
    p = a;
    for (index = 0; index < 10; index++)
        cout << p[index] << " ";
    cout << endl;
    for (index = 0; index < 10; index++)
        p[index] = p[index] + 1;
    for (index = 0; index < 10; index++)
        cout << a[index] << " ";
    cout << endl;
    return 0;
}
```

### Output

0 1 2 3 4 5 6 7 8 9
1 2 3 4 5 6 7 8 9 10

## Creating and Using Dynamic Arrays

One problem with the kinds of arrays you have used thus far is that you must specify the size of the array when you write the program—but you may not know what size array you need until the program is run. For example, an array might hold a list of student identification numbers, but the size of the class may be different each time the program is run. With the kinds of arrays you have used thus far, you must estimate the largest possible size you may need

## DISPLAY 9.5 Explanation of Display 9.4

### (a)

```cpp
IntPtr p;
int a[10];
```
[Illustration: Box 'a' points to an array of 10 question marks. Box 'p' points to a single question mark.]

### (b)

```cpp
for (index = 0; index < 10; index++)
    a[index] = index;
```
[Illustration: Box 'a' points to array values 0 through 9. Box 'p' points to a question mark.]

### (c)

```cpp
p = a;
```
[Illustration: Box 'a' points to array values 0 through 9. Box 'p' points to the start of array 'a'.]
```cpp
for (index=0; index < 10; index++)
    cout << p[index] << " ";
```
> Iterating through p is the same as iterating through a
Output: 0 1 2 3 4 5 6 7 8 9

### (d)

```cpp
for (index = 0; index < 10; index++)
    p[index] = p[index] + 1;
```
[Illustration: Box 'a' points to array values 1 through 10. Box 'p' points to the start of array 'a'.]
```cpp
for (index=0; index < 10; index++)
    cout << a[index] << " ";
```
> Iterating through a is the same as iterating through p
Output: 1 2 3 4 5 6 7 8 9 10

for the array and hope that size is large enough. There are two problems with this. First, you may estimate too low, and then your program will not work in all situations. Second, since the array might have many unused positions, this can waste computer memory. Dynamic arrays avoid these problems. If your program uses a dynamic array for student identification numbers, then the size of the class can be entered as input to the program and the dynamic array can be created to be exactly that size.

### Creating a dynamic array

Dynamic arrays are created using the new operator. The creation and use of dynamic arrays is surprisingly simple. Since array variables are pointer variables, you can use the new operator to create dynamic variables that are arrays and treat these dynamic array variables as if they were ordinary arrays. For example, the following creates a dynamic array variable with ten array elements of type double:

```
typedef double* DoublePtr;
DoublePtr p;
p = new double [10];
```

To obtain a dynamic array of elements of any other type, simply replace double with the desired type. To obtain a dynamic array variable of any other size, simply replace 10 with the desired size.

There are also a number of less obvious things to notice about this example. First, the pointer type that you use for a pointer to a dynamic array is the same as the pointer type you would use for a single element of the array. For instance, the pointer type for an array of elements of type double is the same as the pointer type you would use for a simple variable of type double. The pointer to the array is actually a pointer to the first indexed variable of the array. In the previous example, an entire array with ten indexed variables is created and the pointer p is left pointing to the first of these ten indexed variables.

Also notice that when you call new, the size of the dynamic array is given in square brackets after the type, which in this example is the type double. This tells the computer how much storage to reserve for the dynamic array. If you omit the square brackets and the 10, the computer will allocate enough storage for only one variable of type double, rather than for an array of ten indexed variables of type double. As illustrated in Display 9.6, you can use an int variable in place of the constant 10 so that the size of the dynamic array can be read into the program.

The program in Display 9.6 sorts a list of numbers. This program works for lists of any size because it uses a dynamic array to hold the numbers. The size of the array is determined when the program is run. The user is asked how many numbers there will be, and then the new operator creates a dynamic array of that size. The size of the dynamic array is given by the variable array_size.

Notice the delete statement, which destroys the dynamic array variable a in Display 9.6. Since the program is about to end anyway, we did not really need this delete statement; however, if the program went on to do other
