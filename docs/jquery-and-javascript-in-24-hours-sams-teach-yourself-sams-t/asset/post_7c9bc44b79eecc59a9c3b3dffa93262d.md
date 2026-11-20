
This is called indirection because you are indirectly accessing howOld by means of pAge. Later this hour you see how to use indirection to access a variable's value.

Indirection accesses the value at the address held by a pointer. The pointer provides an indirect way to get the value held at that address.

## The Indirection Operator, or Using Pointers Indirectly

The indirection operator * also is called the dereference operator. When a pointer is dereferenced, the value at the address stored by the pointer is retrieved. Consider the following statements to assign one variable's value to another:

```
unsigned short int howOld = 50;
unsigned short int yourAge;
yourAge = howOld;
```

A pointer provides indirect access to the value of the variable whose address it stores. To assign the value in howOld to the new variable yourAge by way of the pointer pAge, you write the following:

```
unsigned short int howOld = 50;        // create the variable howOld
unsigned short int *pAge = &howOld;  // pAge points to the address of howOld
unsigned short int yourAge;          // create another variable
yourAge = *pAge;                     // assign value at pAge (50) to yourAge
```

The indirection operator * in front of the variable pAge means “the value stored at.” This assignment says, “Take the value stored at the address in pAge and assign it to yourAge.” Another way of thinking about it is “don’t affect the pointer, affect the item stored at the address in the pointer.”

### NOTE

The indirection operator * is used in two distinct ways with pointers: declaration and dereference. When a pointer is declared, the star indicates that it is a pointer, not a normal variable. For example:

```
unsigned short *pAge = nullptr; // make a pointer to an unsigned short
```

When the pointer is dereferenced, the indirection operator indicates that the value at the memory location stored in the pointer is to be accessed, rather than the address itself:

```
*pAge = 5; // assign 5 to the value at pAge
```

Also note that this same character (*) is used as the multiplication operator. The compiler knows which operator to call based on context.

We deal with indirection in our daily lives all the time. If you want to call a friend, you pick their name in your phone's list of contacts (or tell your phone to call that person). The name is a reference to the actual phone number, which the phone dials. When you do that, you rely on indirection.

## Pointers, Addresses, and Variables

It is important to distinguish between a pointer, the address that the pointer holds, and the value at the address held by the pointer. This is the source of much of the confusion about pointers.

Consider the following code fragment:

```
int theVariable = 5;
int *pPointer = &theVariable;
```

theVariable is declared to be an integer variable initialized with the value 5. pPointer is declared to be a pointer to an integer; it is initialized with the address of theVariable. The address that pPointer holds is the address of theVariable. The value at the address that pPointer holds is 5. Figure 10.3 shows a schematic representation of theVariable and pPointer.

![](img/c6e027e41207f35531fd98ccb36ed4fe_154_0.png)

FIGURE 10.3
A schematic representation of memory.

## Manipulating Data by Using Pointers

After a pointer is assigned the address of a variable, you can use that pointer to access the data in that variable. The Pointer program in Listing 10.2 demonstrates how the address of a local variable is assigned to a pointer and how the pointer manipulates the values in that variable.

### LISTING 10.2 The Full Text of Pointer.cpp

```
1: #include <iostream>
2: 
3: int main()
4: {
5:    int myAge;      // a variable
6:   int *pAge = nullptr; // a pointer
7: 
8:   myAge = 5;
9:   pAge = &myAge;  // assign address of myAge to pAge
10:  std::cout << "myAge: " << myAge << "\n";
11:  std::cout << "*pAge: " << *pAge << "\n\n";
12: 
13:  std::cout << "*pAge = 7\n";
14:  *pAge = 7;      // sets myAge to 7
15:  std::cout << "*pAge: " << *pAge << "\n";
16:  std::cout << "myAge: " << myAge << "\n\n";
17: 
18:  std::cout << "myAge = 9\n";
19:  myAge = 9;
20:  std::cout << "*pAge: " << *pAge << "\n";
21:  std::cout << "myAge: " << myAge << "\n\n";
22: 
23:  return 0;
24: }
```

Because the program uses nullptr, a recent addition to the C++ language, it must be compiled with the flag --std=c++14. Here's this program's output:

```
myAge: 5
*pAge: 5
*pAge = 7
*pAge: 7
myAge: 7
myAge: 9
*pAge: 9
```

This program declares two variables: an int myAge and a pointer pAge, which is a pointer to an int and holds the address of myAge. myAge is assigned the value 5 in line 8; this is verified by the output.

In line 9, pAge is assigned the address of myAge. In line 11, pAge is dereferenced and displayed, showing that the value at the address that pAge stores is the 5 stored in myAge. In line 14, the value 7 is assigned to the variable at the address stored in pAge. This sets myAge to 7, and the output confirms this.

In line 19, the value 9 is assigned to the variable myAge. This value is obtained directly in line 20 and indirectly—by dereferencing pAge—in line 21.

## Examining Addresses Stored in Pointers

Pointers enable you to manipulate addresses without ever knowing their real value. After this hour, you’ll take it on faith that when you assign the address of a variable to a pointer, the pointer really has the address of that variable as its value. But just this once, why not check to make sure? The PointerCheck program in Listing 10.3 puts a pointer to the test.

### LISTING 10.3 The Full Text of PointerCheck.cpp

```
#include <iostream>

int main()
{
   unsigned short int myAge = 5, yourAge = 10;
   unsigned short int *pAge = &myAge; // a pointer
   // unused

   std::cout << "myAge:\t" << *pAge << ", yourAge" << "\n";
   std::cout << "*pAge:\t" << *pAge << ", &myAge" << "\n";
   std::cout << "\tyourAge:\t" << *pAge << ", &yourAge" << "\n";
   std::cout << "\tpAge:\t" << pAge << "\n";
   std::cout << "\t&pAge:\t" << &pAge << "\n";

   pAge = &yourAge; // reassign the pointer

   std::cout << "myAge:\t" << *pAge << ", myAge" << "\n";
   std::cout << "*pAge:\t" << *pAge << ", &myAge" << "\n";
   std::cout << "\tyourAge:\t" << *pAge << ", &yourAge" << "\n";
   std::cout << "\tpAge:\t" << pAge << "\n";
   std::cout << "\t&pAge:\t" << &pAge << "\n";

   return 0;
}
```

This program produces the following output:

```
myAge: 5
yourAge: 10
&myAge: 0x60fe9e
&yourAge: 0x60fe9c
pAge: 0x60fe9e
*pAge: 5

myAge: 5
yourAge: 10
&myAge: 0x60fe9e
&yourAge: 0x60fe9c
pAge: 0x60fe9c
*pAge: 10

&pAge: 0x60fe98
```

Your output will differ because each computer stores variables at different addresses, depending on what else is in memory and how much memory is available.

In line 5, myAge and yourAge are declared to be variables of type unsigned short integer. In line 6, pAge is declared to be a pointer to an unsigned short integer, and it is initialized with the address of the variable myAge.

Lines 8-11 print the values and the addresses of myAge and yourAge. Line 13 displays the contents of pAge, which is the address of myAge. Line 14 displays the result of dereferencing pAge, which displays the value at pAge—the value in myAge, or 5.

This is the essence of pointers. Line 13 shows that pAge stores the address of myAge, and line 14 shows how to get the value stored in myAge by dereferencing the pointer pAge. Make sure that you understand this fully before you go on. Study the code and look at the output.

In line 16, pAge is reassigned to point to the address of yourAge. The values and addresses are displayed again. The output shows that pAge now has the address of the variable yourAge, and that dereferencing obtains the value in yourAge.

Line 26 displays the address of pAge itself. Like any variable, it too has an address, and that address can be stored in a pointer. (Assigning the address of a pointer to another pointer will be discussed shortly.)

## Why Use Pointers?

So far, you've seen step-by-step details of assigning a variable's address to a pointer. In practice, though, you would never do this. After all, why bother with a pointer when you already have a variable with access to that value? The only reason for this kind of pointer manipulation of a variable is to demonstrate how pointers work.
