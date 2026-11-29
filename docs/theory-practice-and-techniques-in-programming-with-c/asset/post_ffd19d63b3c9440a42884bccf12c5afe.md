
collection. J Appl Crystallogr. 2004, 37: 399-409. 10.1107/S0021889804005874.

34. Steller I, Bolotovsky R, Rossmann MG: An algorithm for automatic indexing of oscillation images using Fourier analysis. J Appl Crystallogr. 1997, 30: 1036-1040. 10.1107/S0021889897008777.

35. Terwilliger TC, Berendzen J: Automated MAD and MIR structure solution. Acta Crystallogr D. 1999, 55: 849-861.

36. Wu ZD, Jiang T, Su WJ: Efficient computation of shortest absent words in a genomic sequence. Inform Process Lett. 2010, 110 (14-15): 596-601. 10.1016/j.ipl.2010.05.008.

37. Wulf W, Shaw M: Global variable considered harmful. SIGPLAN Notices. 1973, 8: 28-34.

![](img/a731e61117de9fb6458a81831effc8ca_286_0.png)

# POINTERS

## 7.1 BASIC CONCEPT OF POINTERS

### KEY NOTES

A pointer provides a way of accessing a variable without referring to the variable directly. The mechanism used for this is the address of the variable. A program statement can refer to a variable indirectly using the address of the variable as a sort of post office box. A pointer is a variable that can only hold a memory address.

### Declaring a pointer

Pointers are declared to point to a particular datatype. A “&” is written after the type to indicate that this is a pointer to that type.

### Pointers and Memory Addresses

During program execution, each object (such as a variable or an array) is located somewhere in an area of memory. The location of an object in the memory is called its address. In C++ there is an address (or referencing) operator, &, which allows you to obtain an object's address.

### Learning Objectives

- Describe the how to using pointers in C++
- Explain the declaration of pointers

### Definition

A pointer is a variable whose value is the address of another variable. Like any variable or constant, you must declare a pointer before you can work with it. The general form of a pointer variable declaration is:

type *var-name;

Here, type is the pointer's base type; it must be a valid C++ type and var-name is the name of the pointer variable. The asterisk you used to declare a pointer is the same asterisk that you use for multiplication. However, in this statement the asterisk is being used to designate a variable as a pointer. Following are the valid pointer declaration:

```
int *ip; // pointer to an integer
double *dp; // pointer to a double
float *fp; // pointer to a float
char *ch // pointer to character
```

The actual data type of the value of all pointers, whether integer, float, character, or otherwise, is the same, a long hexadecimal number that represents a memory address. The only difference between pointers of different data types is the data type of the variable or constant that the pointer points to.

C++ is a very rich language with so many features. Pointer is one of the powerful feature of C++. Pointers allows direct dealing with memory addresses and helps in creating and manipulating dynamic data structures like linked list, queues and stacks.

C++ pointers are easy and fun to learn. Some C++ tasks are performed more easily with pointers, and other C++ tasks, such as dynamic memory allocation, cannot be performed without them. As you know every variable has its memory location and every memory location has its address defined which can be accessed using ampersand (&) **operator** which denotes an address in memory.

*Operator* is an object that is capable of manipulating a value or operator.

```
#include <iostream>
using namespace std;

int main () {
   int var1;
   char var2[10];

   cout << "Address of var1 variable: ";
   cout << &var1 << endl;

   cout << "Address of var2 variable: ";
   cout << &var2 << endl;

   return 0;
}
```

When the above code is compiled and executed, it produces result something as follows:

```
Address of var1 variable: 0xbffeb5c0
Address of var2 variable: 0xbffeb5b6
```

### Using Pointers in C++

There are few important operations, which we will do with the pointers very frequently.

- We define a pointer variables
- Assign the address of a variable to a pointer and
- Finally access the value at the address available in the **pointer** variable. This is done by using unary operator * that returns the value of the variable located at the address specified by its operand.

Pointer is a variable that contains a memory address. Very often this address is the location of another variable.

Following example makes use of these operations:

```
#include <iostream>
using namespace std;
int main () {
   int var = 20;   // actual variable declaration.
   int *ip;    // pointer variable

   ip = &var;  // store address of var in pointer variable

   cout << "Value of var variable: ";
   cout << var << endl;

   // print the address stored in ip pointer variable
   cout << "Address stored in ip variable: ";
   cout << ip << endl;

   // access the value at the address available in pointer
   cout << "Value of *ip variable: ";
   cout << *ip << endl;

   return 0;
}
```

When the above code is compiled and executed, it produces result something as follows:

Value of var variable: 20

Address stored in ip variable: 0xbfc601ac

Value of *ip variable: 20

### Advantages of pointers

There are some advantages of pointers, such as:

- Pointers improve the efficiency of the certain routines by sharing them between numbers of entities. It allows different sections of the code to share information easily
- Pointers enable complex “linked” data structures like linked lists and binary trees & graphs
- It is a way through which **memory** location of the variables can be directly manipulated as and when required

**Memory** is internal storage areas in the computer. The term memory identifies data storage that comes in the form of chips.

### Declaration of Pointers

A “pointer declaration” names a pointer variable and specifies the type of the object to which the variable points. A variable declared as a pointer holds a memory address.

### Address-of operator (&)

The address of a variable can be obtained by preceding the name of a variable with an ampersand sign (&), known as _address-of-operator_. For example:

```
foo = &myvar;
```

This would assign the address of variable myvar to foo; by preceding the name of the variable myvar with the _address-of operator_ (&), we are no longer assigning the content of the variable itself to foo, but its address.

The actual address of a variable in memory cannot be known before runtime, but let’s assume, in order to help clarify some concepts, that myvar is placed during runtime in the memory address 1776.

In this case, consider the following code fragment:

278
Theory, Practice and Techniques in Programming with C++

```
myvar = 25;

    foo = &myvar;

    bar = myvar;
```

The values contained in each variable after the execution of this are shown in the following diagram:

![](img/a731e61117de9fb6458a81831effc8ca_291_0.png)

- First, we have assigned the value 25 to myvar (a variable whose address in memory we assumed to be 1776).
- The second statement assigns foo the address of myvar, which we have assumed to be 1776.
- Finally, the third statement, assigns the value contained in myvar to bar. This is a standard assignment operation, as already done many times in earlier chapters.

The main difference between the second and third statements is the appearance of the *address-of* operator (&).

The variable that stores the address of another variable (like foo in the previous example) is what in C++ is called a *pointer*. Pointers are a very powerful feature of the language that has many uses in lower level programming. A bit later, we will see how to declare and use pointers.

### Dereference operator (*)

A variable which stores the address of another variable is called a *pointer*. Pointers are said to “point to” the variable whose address they store.

An interesting property of pointers is that they can be used to access the variable they point to directly. This is done by preceding the pointer name with the *dereference operator* (*).* The operator itself can be read as “value pointed to by”.

Therefore, following with the values of the previous example, the following statement:

```
baz = *foo;
```
