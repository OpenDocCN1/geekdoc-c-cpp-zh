
The special character \t in Listing 10.1 causes a tab character to be inserted in the output. This is a simple way of creating columns. There are other useful characters like this in addition to the newline character \n.
The \\ character is used to display a backslash.
The \' character is used to display a single quote.
The \" character is used to display a double quote.

Three variables are declared and initialized: a short in line 5, an unsigned long in line 6, and a long in line 7. Their values and addresses are displayed in lines 9-14 by using the address of operator &.

The value of shortVar is 5 (as expected), and its address is 0x8cf:9ff4. This complicated address is computer specific and can change slightly each time the program is run. Your results will differ. What doesn't change, however, is that the difference in the first two addresses is 4 bytes if your computer uses 4-byte short integers. The difference between the second and third is 8 bytes if your computer uses 4-byte long integers. Figure 10.2 illustrates how the variables in this program would be stored in memory. (Note that on some computers the difference will be 4 bytes on both, depending on how your compiler is configured.)

![](img/59b3c6cc5fde16af3a03983a4790e2b1_151_0.png)

There is no reason why you would need to know the actual numeric value of the address of each variable. What you care about is that each one has an address and that the right amount of memory is set aside.

How does the compiler know how much memory each variable needs? You tell the compiler how much memory to allow for your variables by declaring the variable's type.

Therefore, if you declare your variable to be of type unsigned long, the compiler knows to set aside 4 bytes of memory because every unsigned long takes 4 bytes. The compiler takes care of assigning the actual address.

When a pointer is allocated, the compiler assigns enough memory to hold an address in your hardware and operating system environment. The size of a pointer might or might not be the same size as an integer, so be sure you make no assumptions.

## Storing the Address in a Pointer

Every variable has an address. Even without knowing the specific address of a given variable, you can store that address in a pointer.

For example, suppose that the variable howOld is an integer. To declare a pointer called pAge to hold its address, you write the following statement:

```
int *pAge = NULL;
```

This declares pAge to be a pointer to int. That is, pAge is declared to hold the address of an int.

Pointers can have any name that is legal for other variables. This book follows the convention of naming all pointers with an initial p and a second letter capitalized, as in pAge.

Note that pAge is a variable like any other variable. When you declare an integer variable, it is set up to hold an integer. When you declare a pointer variable like pAge, it is set up to hold an address. A pointer is just a special type of variable that holds the address of an object in memory; in this case, pAge is holding the address of an integer variable.

You declare the type of variable you want the pointer to point to. This tells the compiler how to treat the memory at the location the pointer points to. The pointer itself contains an address.

In this example, pAge is initialized to NULL. A pointer whose value is NULL is called a null pointer. All pointers, when they are created, should be initialized to something. If you don't know what you want to assign to the pointer, assign NULL. A pointer that is not initialized is called a wild pointer. Wild pointers are dangerous.

You also might see pointers initialized to 0 like this:

```
int *pAge = 0;
```

The result should be the same as if you initialized it to NULL, but technically 0 is an integer constant, and NULL is an address constant of 0.

> The next version of C, C++0x, has a new nullptr constant that represents a null pointer. When your C++ compiler supports this new version, use nullptr instead of 0 or NULL.

If you initialize the pointer to 0 or NULL, you must specifically assign the address of howOld to pAge. Here's code that shows how to do that:

```
int howOld = 50; // make a variable
int *pAge = 0; // make a pointer
pAge = &howOld; // put howOld's address in pAge
```

The first line creates a variable—howOld, whose type is unsigned short int—and initializes it with the value 50. The second line declares pAge to be a pointer to type unsigned short int and initializes the address to 0. You know that pAge is a pointer because of the asterisk (*) after the variable type and before the variable name.

The third and final line assigns the address of howOld to the pointer pAge. You can tell that the address of howOld is being assigned to the pointer because of the address of operator &. If the address of operator was not used, the value of howOld would be assigned instead of its address. That value might be a valid address somewhere in memory, but that would be entirely a coincidence.

> Assigning a nonpointer to a pointer variable is a common error. Fortunately, the compiler will detect this and fail with an “invalid conversion” error.

At this point, pAge has as its value the address of howOld. In turn, howOld has the value 50. You could have accomplished this with fewer steps:

```
unsigned short int howOld = 50; // make a variable
unsigned short int *pAge = &howOld; // make pointer to howOld
```

pAge is a pointer that now contains the address of the howOld variable. Using pAge, you actually can determine the value of howOld, which in this case is 50. Accessing howOld by using the pointer pAge is called indirection because you are indirectly accessing howOld by means of pAge. Later this hour you see how to use indirection to access a variable’s value.

Indirection accesses the value at the address held by a pointer. The pointer provides an indirect way to get the value held at that address.

## The Indirection Operator, or Using Pointers Indirectly

The indirection operator * is also called the dereference operator. When a pointer is dereferenced, the value at the address stored by the pointer is retrieved. Consider the following statements to assign one variable's value to another:

```
unsigned short int howOld = 50;
unsigned short int *pAge;
yourAge = howOld;
```

A pointer provides indirect access to the value of the variable whose address it stores. To assign the value in howOld to the new variable yourAge by way of the pointer pAge, you write the following:

```
unsigned short int howOld = 50;    // create the variable howOld
unsigned short int *pAge = &howOld; // pAge points to the address of howOld
unsigned short int yourAge;        // create another variable
yourAge = *pAge;                   // assign value at pAge (50) to yourAge
```

The indirection operator * in front of the variable pAge means “the value stored at.” This assignment says, “Take the value stored at the address in pAge and assign it to yourAge.” Another way of thinking about it is “don’t affect the pointer, affect the item stored at the address in the pointer.”

> The indirection operator * is used in two distinct ways with pointers: declaration and dereference. When a pointer is declared, the star indicates that it is a pointer, not a normal variable. For example:
> unsigned short *pAge = NULL; // make a pointer to an unsigned short
> When the pointer is dereferenced, the indirection operator indicates that the value at the memory location stored in the pointer is to be accessed, rather than the address itself:
> *pAge = 5; // assign 5 to the value at pAge
> Also note that this same character (*) is used as the multiplication operator. The compiler knows which operator to call based on context.

We deal with indirection in our daily lives all the time. If you want to call the local pizza shop to order dinner but do not know their phone number, you go to the phone book to look it up. That information source is not the pizza shop, but it contains the “address” (phone number) of the pizza shop. When you do that, you perform indirection!
