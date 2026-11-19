
As the dereference operator, such as

```cpp
(*pCount)++;
```

Don't worry. The compiler can tell what the symbol * is used for in a program.

A pointer variable is declared with a type such as `int` or `double`. You have to assign the address of the variable of the same type. It is a syntax error if the type of the variable does not match the type of the pointer. For example, the following code is wrong:

```cpp
int area = 1;
double* pArea = &area; // Wrong
```

You can assign a pointer to another pointer of the same type, but cannot assign a pointer to a nonpointer variable. For example, the following code is wrong:

```cpp
int area = 1;
int* pArea = &area;
int i = pArea; // Wrong
```

Pointers are variables. So, the naming conventions for variables are applied to pointers. So far, we have named pointers with prefix p, such as pCount and pArea. However, it is impossible to enforce this convention. Soon you will realize that an array name is actually a pointer.

Like a local variable, a local pointer is assigned an arbitrary value if you don't initialize it. A pointer can be initialized to 0, which is a special value to indicate that the pointer points to nothing. To prevent errors, you should always initialize pointers. Dereferencing a pointer that is not initialized could cause a fatal runtime error or it could accidentally modify important data. A number of C++ libraries including <iostream> define NULL as a constant with value 0. It is more descriptive to use NULL than 0.

Suppose pX and pY are two pointer variables for variables x and y, as shown in Figure 11.2. To understand the relationships between the variables and their pointers, let us examine the effect of assigning pY to pX and *pY to *pX.

The statement pX = pY assigns the content of pY to pX. The content of pY is the address of variable y. So, after this assignment, pX and pY contain the same content, as pictured in Figure 11.2a.

Now consider *pX = *pY. With the asterisk symbol in front of pX and pY, you are dealing with the variables pointed to by pX and pY. *pX refers to the contents in x and *pY refers to the contents in y. So the statement *pX = *pY assigns 6 to *pX, as pictured in Figure 11.2b.

You can declare an int pointer using the syntax

```cpp
int * p;
```

or

```cpp
int *p;
```

or

```cpp
int * p;
```

All these are equivalent. Which one is better is a matter of personal preference. This book uses the style `int* p` for declaring a pointer for two reasons:

- 1. `int* p` clearly separates the type `int*` from the identifier `p`. `p` is of the type `int*`, not of the type `int`.

![](img/a3e51f581794c1a71fc8822a36605679_440_0.png)

FIGURE 11.2 (a) pY is assigned to pX; (b) *pY is assigned to *pX.

- 2. Later in the book, you will see that a function may return a pointer. It is more intuitive to write the function header as

```cpp
typeName* functionName(parameterList);
```

rather than

```cpp
typeName *functionName(parameterList);
```

One drawback of using the int* p style syntax is that it may lead to a mistake like this:

```cpp
int* p1, p2;
```

This line seems as if it declares two pointers, but it is actually same as

```cpp
int *p1, p2;
```

We recommend that you always declare a pointer variable in a single line like this:

```cpp
int* p1;
int* p2;
```

### Check Point

- 11.1 How do you declare a pointer variable? Does a local pointer variable have a default value?
- 11.2 How do you assign a variable's address to a pointer variable? What is wrong in the following code?

```cpp
int x = 30;
int* px = x;
cout << "*x is " << *x << endl;
cout << "x is " << px << endl;
```

- 11.3 Show the printout of the following code:

```cpp
int x = 30;
int* p = &x;
cout << *p << endl;
int y = 40;
p = &y;
cout << *p << endl;
```

- 11.4 Show the printout of the following code:

```cpp
double x = 3.5;
double* p1 = &x;
double y = 4.5;
double* p2 = &y;
cout << *p1 + *p2 << endl;
```

- 11.5 Show the printout of the following code:

```cpp
string s = "ABCD";
string* p = &s;
cout << p << endl;
cout << *p << endl;
cout << (*p)[0] << endl;
```

- 11.6 What is wrong in the following code?

```cpp
double x = 3.0;
int* pX = &x;
```

- 11.7 Are both variables p1 and p2 pointers if p1 and p2 are defined as follows:

```cpp
double* p1, p2;
```

## 11.3 Defining Synonymous Types Using the typedef Keyword

A synonym can be defined using the typedef keyword.

Recall that the unsigned type is synonymous to unsigned int. C++ enables you to define custom synonymous types using the typedef keyword. Synonymous types can be used to simplify coding and avoid potential errors.

The syntax to define a new synonym for an existing data type is as follows:

```cpp
typedef existingType newType;
```

For example, the following statement defines integer as a synonym for int:

```cpp
typedef int integer;
```

So, now you can declare an `int` variable using

```cpp
integer value = 40;
```

The `typedef` declaration does not create new data types. It merely creates a synonym for a data type. This feature is useful to define a pointer type name to make the program easy to read. For example, you can define a type named `intPointer` for `int*` as follows:

```cpp
typedef int* intPointer;
```

An integer pointer variable can now be declared as follows:

```cpp
intPointer p;
```

which is the same as

```cpp
int* p;
```

One advantage of using a pointer type name is to avoid the errors involving missing asterisks. If you intend to declare two pointer variables, the following declaration is wrong:

```cpp
int* p1, p2;
```

A good way to avoid this error is to use the synonymous type `intPointer` as follows:

```cpp
intPointer p1, p2;
```

With this syntax, both `p1` and `p2` are declared as variables of the `intPointer` type.

- 11.8 How do you define a new type named `doublePointer` that is synonymous to `double*`?

## 11.4 Using const with Pointers

A constant pointer points to a constant memory location, but the actual value in the memory location can be changed.

You have learned how to declare a constant using the `const` keyword. Once it is declared, a constant cannot be changed. You can declare a constant pointer. For example:

```cpp
double radius = 5;
double* const p = &radius;
```

Here `p` is a constant pointer. It must be declared and initialized in the same statement. You cannot assign a new address to `p` later. Though `p` is a constant, the data pointed to by `p` is not constant. You can change it. For example, the following statement changes radius to 10:

```cpp
*p = 10;
```

Can you declare that dereferenced data be constant? Yes. You can add the `const` keyword in front of the data type, as follows:

```cpp
const double* const pValue = &radius;
```

In this case, the pointer is a constant, and the data pointed to by the pointer is also a constant.

If you declare the pointer as

```cpp
const double* p = &radius;
```

then the pointer is not a constant, but the data pointed to by the pointer is a constant.

For example:

```cpp
double radius = 5;
double* const p = &radius;
double length = 5;
*p = 6; // OK
p = &length; // Wrong because p is constant pointer
```

```cpp
const double* p1 = &radius;
*p1 = 6; // Wrong because p1 points to a constant data
p1 = &length; // OK
```

```cpp
const double* const p2 = &radius;
*p2 = 6; // Wrong because p2 points to a constant data
p2 = &length; // Wrong because p2 is a constant pointer
```

- 11.9 What is wrong in the following code?

```cpp
int x;
int* const p = &x;
int y;
p = &y;
```

- 11.10 What is wrong in the following code?

```cpp
int x;
const int* p = &x;
int y;
p = &y;
*p = 5;
```

## 11.5 Arrays and Pointers

A C++ array name is actually a constant pointer to the first element in the array:

An array without a bracket and a subscript actually represents the starting address of the array.

In this sense, an array is essentially a pointer. Suppose you declare an array of int values as follows:

```cpp
int list[6] = {11, 12, 13, 14, 15, 16};
```

The following statement displays the starting address of the array:

```cpp
cout << "The starting address of the array is " << list << endl;
```

Figure 11.3 shows the array in memory. C++ allows you to access the elements in the array using the dereference operator. To access the first element, use *list. Other elements can be accessed using *(list + 1), *(list + 2), *(list + 3), *(list + 4), and *(list + 5).

An integer may be added to or subtracted from a pointer. The pointer is incremented or decremented by that integer times the size of the element to which the pointer points.

Array list points to the starting address of the array. Suppose this address is 1000. Will list + 1 be 1001? No. It is 1000 + sizeof(int). Why? Since list is declared as an
