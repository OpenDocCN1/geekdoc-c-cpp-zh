
## The Address-Of Operator

What you need is the address-of operator, &. This is a unary operator that obtains the address of a variable. It's also called the reference operator, for reasons I will discuss later in this chapter. To set up the pointer that I have just discussed, you could write this assignment statement:

```
pnumber = &number; // Store address of number in pnumber
```

The result of this operation is illustrated in Figure 4-5.

![](img/285328c3dc38864544b261ce1963585c_223_0.png)

FIGURE 4-5 pnumber = &number;

You can use the operator & to obtain the address of any variable, but you need a pointer of the appropriate type to store it. If you want to store the address of a double variable, for example, the pointer must have been declared as type double*, which is type 'pointer to double'.

## Using Pointers

Taking the address of a variable and storing it in a pointer is all very well, but the really interesting aspect is how you can use it. Fundamental to using a pointer is accessing the data value in the variable to which a pointer points. This is done using the indirection operator *.

## The Indirection Operator

You use the indirection operator, *, with a pointer to access the contents of the variable that it points to. The name 'indirection operator' stems from the fact that the data is accessed indirectly. It is also called the dereference operator, and the process of accessing the data in the variable pointed to by a pointer is termed de-referencing the pointer.

One aspect of this operator that can seem confusing is the fact that you now have several different uses for the same symbol, *. It is the multiply operator, it serves as the indirection operator, and it is used in the declaration of a pointer. Each time you use *, the compiler is able to distinguish its meaning by the context. When you multiply two variables, x*y for instance, there's no meaningful interpretation of this expression for anything other than a multiply operation.

## Why Use Pointers?

A question that usually springs to mind at this point is, “Why use pointers at all?” After all, taking the address of a variable you already know and sticking it in a pointer so that you can dereference it seems like overhead you can do without. There are several reasons why pointers are important.

As you will see shortly, you can use pointer notation to operate on data stored in an array, which often executes faster than if you use array notation. Also, when you get to define your own functions later in the book, you will see that pointers are used extensively for enabling access within a function to large blocks of data, such as arrays, that are defined outside the function. Most importantly, however, you will also see that you can allocate space for variables dynamically — that is, during program execution. This sort of capability allows your program to adjust its use of memory depending on the input to the program. Because you don’t know in advance how many variables you are going to create dynamically, a primary way you have for doing this is using pointers — so make sure you get the hang of this bit.

## Initializing Pointers

Using pointers that aren’t initialized is extremely hazardous. You can easily overwrite random areas of memory through an uninitialized pointer. The resulting damage depends on how unlucky you are, so it’s more than just a good idea to initialize your pointers. It’s very easy to initialize a pointer to the address of a variable that has already been defined. Here you can see that I have initialized the pointer pnumber with the address of the variable number just by using the operator & with the variable name:

```
int number(0); // Initialized integer variable
int* pnumber(&number); // Initialized pointer
```

When initializing a pointer with the address of another variable, remember that the variable must already have been declared prior to the pointer declaration.

Of course, you may not want to initialize a pointer with the address of a specific variable when you declare it. In this case, you can initialize it with the pointer equivalent of zero. For this, Visual C++ provides the literal nullptr — a pointer literal that does not point to anything — so you can declare and initialize a pointer using the following statement:

```
int* pnumber(nullptr); // Pointer not pointing to anything
```

This ensures that the pointer doesn’t contain an address that will be accepted as valid, and provides the pointer with a value that you can check in an if statement, such as:

```
if(pnumber == nullptr)
    cout << endl << "*pnumber does not point to anything.*";
```

nullptr is a feature introduced by the new standard for C++ that is supported by the Visual C++ 2010 compiler. In the past, 0 or NULL (which is a macro for which the compiler will substitute 0) have been used to initialize a pointer, and of course, these still work. However, it is much better to use nullptr to initialize your pointers.

> NOTE The reason for introducing nullptr into the C++ language is to remove potential confusion between the literal 0 as an integral value and 0 as a pointer. Having a dual meaning for the literal 0 can cause problems in some circumstances. nullptr is of type std::nullptr_t and cannot be confused with a value of any other type. nullptr can be implicitly converted to any pointer type but cannot be implicitly converted to any integral type except type bool.

Because the literal nullptr can be implicitly converted to type bool, you can check the status of the pointer pnumber like this:

```
if (!pnumber)
cout << endl << "pnumber does not point to anything.";
```

nullptr converts to the bool value false, and any other pointer value converts to true. Thus, if pnumber contains nullptr, the if expression will be true and will cause the message to be written to the output stream.

## TRY IT OUT Using Pointers

You can try out various aspects of pointer operations with an example:

![](img/285328c3dc38864544b261ce1963585c_225_0.png)

```
// Ex4_05.cpp
// Exercising pointers
#include <iostream>
using std::cout;
using std::endl;
using std::hex;
using std::dec;

int main()
{
    long* pnumber1; // Pointer declaration & initialization
    long number1(55), number2(99);

    pnumber1 = &number1; // Store address in pointer
    *pnumber1 += 11; // Increment number1 by 11
    cout << endl
    << "*number1 = " << *number1
    << " * pnumber1 = " << hex << pnumber1;

    pnumber1 = &number2; // Change pointer to address of number2
    number1 = *pnumber1*10; // 10 times number2

    cout << endl
    << "*number1 = " << dec << number1
    << " * pnumber1 = " << hex << pnumber1
    << " *pnumber = " << dec << *pnumber;
cout << endl;
return 0;
}
```

You should compile and execute the release version of this example. The debug version will add extra bytes, used for debugging purposes, that will cause the variables to be separated by 12 bytes instead of 4. On my computer, this example generates the following output:

```
number1 = 66 &number1 = 0012FEC8
number1 = 990 pnumber = 0012FEBC *pnumber = 99
```

## How It Works

There is no input to this example. All operations are carried out with the initializing values for the variables. After storing the address of number1 in the pointer pnumber, the value of number1 is incremented indirectly through the pointer in this statement:

```
*pnumber += 11; // Increment number1 by 11
```

The indirection operator determines that you are adding 11 to the contents of the variable pointed to by pnumber, which is number1. If you forgot the * in this statement, you would be attempting to add 11 to the address stored in the pointer.

The values of number1, and the address of number1 that is stored in pnumber, are displayed. You use the hex manipulator to generate the address output in hexadecimal notation.

You can obtain the value of ordinary integer variables as hexadecimal output by using the manipulator hex. You send it to the output stream in the same way that you have applied endl, with the result that all following output is in hexadecimal notation. If you want the following output to be decimal, you need to use the manipulator dec in the next output statement to switch the output back to decimal mode again.

After the first line of output, the contents of pnumber2 is set to the address of number2. The variable number1 is then changed to the value of 10 times number2:

```
number1 = *pnumber*10; // 10 times number2
```

This is calculated by accessing the contents of number2 indirectly through the pointer. The second line of output shows the results of these calculations.

The address values you see in your output may well be different from those shown in the output here since they reflect where the program is loaded in memory, which depends on how your operating system is configured. The 0x prefixing the address values indicates that they are hexadecimal numbers.
