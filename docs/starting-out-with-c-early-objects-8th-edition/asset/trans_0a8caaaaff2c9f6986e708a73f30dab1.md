

## CHAPTER 10 Pointers

### TOPICS

- 10.1 Pointers and the Address Operator
- 10.2 Pointer Variables
- 10.3 The Relationship Between Arrays and Pointers
- 10.4 Pointer Arithmetic
- 10.5 Initializing Pointers
- 10.6 Comparing Pointers
- 10.7 Pointers as Function Parameters
- 10.8 Pointers to Constants and Constant Pointers
- 10.9 Focus on Software Engineering: Dynamic Memory Allocation
- 10.10 Focus on Software Engineering: Returning Pointers from Functions
- 10.11 Pointers to Class Objects and Structures
- 10.12 Focus on Software Engineering: Selecting Members of Objects
- 10.13 United Cause Relief Agency Case Study
- 10.14 Tying It All Together: Pardon Me, Do You Have the Time?

### 10.1 Pointers and the Address Operator

> CONCEPT: Every variable is assigned a memory location whose address can be retrieved using the address operator &. The address of a memory location is called a pointer.

Every variable in an executing program is allocated a section of memory large enough to hold a value of that variable's type. Current C++ compilers that run on PCs usually allocate a single byte to variables of type char, two bytes to variables of type short, four bytes to variables of type float and long, and 8 bytes to variables of type double.

Each byte of memory has a unique address. A variable's address is the address of the first byte allocated to that variable. Suppose that the following variables are defined in a program:

```
char letter;
short number;
float amount;
```

Figure 10-1 illustrates how they might be arranged in memory and shows their addresses.

### Figure 10-1

![](img/34e6087a6b084e502c9233c5b61bc3ee_664_0.png)

In Figure 10-1, the variable `letter` is shown at address 1200, `number` is at address 1201, and `amount` is at address 1203.

The addresses of the variables shown in Figure 10-1 are somewhat arbitrary and are used for illustrative purposes only. In fact, most compilers allocate space in such a way that individual variables are always assigned even addresses. This is because current computer hardware can access data that resides at even addresses faster than data that resides at odd addresses.

C++ has an address operator & that can be used to retrieve the address of any variable. To use it, place it before the variable whose address you want. Here is an expression that returns the address of the variable `amount`:

```
&amount
```

And here is a statement that displays the variable's address to the screen:

```
cout << long(&amount);
```

By default, C++ prints addresses in hexadecimal. Here we have used a function-style cast to long to make the address print in the usual decimal format. Program 10-1 demonstrates the use of the address operator to display addresses of variables.

### Program 10-1

```
// This program uses the & operator to determine a
// variable's address.
#include <iostream>
using namespace std;

char letter;
short number;
float amount;
(program continues)
```

### Program 10-1 (continued)

```
9 double profit;
10 char ch;
11
12 int main()
13 {
14 // Print address of each variable
15 // The cast to long makes addresses print in decimal
16 // rather than in hexadecimal
17 cout << "Address of letter is: "
18 << long(&letter) << endl;
19 cout << "Address of number is: "
20 << long(&number) << endl;
21 cout << "Address of amount is: "
22 << long(&amount) << endl;
23 cout << "Address of profit is: "
24 << long(&profit) << endl;
25 cout << "Address of ch is: "
26 << long(&ch) << endl;
27 return 0;
28 }
```

### Program Output

```
Address of letter is: 4468752
Address of number is: 4468754
Address of amount is: 4468756
Address of profit is: 4468760
Address of ch is: 4468768
```

The value &amount specifies the location of the variable amount in the computer's memory: in a sense, it points to amount. A value that represents the address of a memory location, or holds the address of some variable, is called a *pointer*.

### 10.2 Pointer Variables

**CONCEPT:** A pointer variable is a variable that holds addresses of memory locations.

Like other data values, memory addresses, or pointer values, can be stored in variables of the appropriate type. A variable that stores an address is called a *pointer variable*, but is often simply referred to as just a *pointer*. The definition of a pointer variable, say `ptr`, must specify the type of data that `ptr` will point to. Here is an example:

```
int *ptr;
```

The asterisk before the variable name indicates that `ptr` is a pointer variable, and the `int` data type indicates that `ptr` can only be used to point to, or hold addresses of, integer variables. This definition is read as “`ptr` is a pointer to `int`.” It is also useful to think of `*ptr` as the “variable that `ptr` points to.” With this view, the definition of `ptr` just given can be read as “the variable that `ptr` points to has type `int`.” Because the asterisk (*) allows you to pass from a pointer to the variable being pointed to, it is called the *indirection operator*.

Some programmers prefer to declare pointers with the asterisk next to the type name, rather than the variable name. For example, the declaration shown above could be written as:

```
int* ptr;
```

This style of declaration might visually reinforce the fact that ptr’s data type is not int, but pointer-to-int. Both declaration styles are correct.

Program 10-2 demonstrates a very simple usage of a pointer: storing and printing the address of another variable.

### Program 10-2

```
// This program stores the address of a variable in a pointer.
#include <iostream>
using namespace std;

int main()
{
   int x = 25; // int variable
   int *ptr; // Pointer variable, can point to an int

   ptr = &x; // Store the address of x in ptr
   cout << "The value in x is " << x << endl;
   cout << "The address of x is " << ptr << endl;
   return 0;
}
```

### Program Output

The value in x is 25
The address of x is 0x7e00

In Program 10-2, two variables are defined: x and ptr. The variable x is an int, while ptr is a pointer to an int. The variable x is initialized with 25, while ptr is assigned the address of x with the following statement:

```
ptr = &x;
```

Figure 10-2 illustrates the relationship between ptr and x.

### Figure 10-2

![](img/34e6087a6b084e502c9233c5b61bc3ee_666_0.png)

As shown in Figure 10-2, the variable x is located at memory address 0x7e00 and contains the number 25, while the pointer ptr contains the address 0x7e00. In essence, ptr “points” to the variable x.

You can use a pointer to indirectly access and modify the variable being pointed to. In Program 10-2, for instance, ptr could be used to change the contents of the variable x. When the indirection operator is placed in front of a pointer variable name, it dereferences the pointer. When you are working with a dereferenced pointer, you are actually working with the value the pointer is pointing to. This is demonstrated in Program 10-3.

### Program 10-3

```
// This program demonstrates the use of the indirection
// operator.
#include <iostream>
using namespace std;

int main()
{
   int x = 25;      // int variable
   int *ptr;        // Pointer variable, can point to an int

   ptr = &x;        // Store the address of x in ptr

   // Use both x and ptr to display the value in x
   cout << "Here is the value in x, printed twice:\n";
   cout << x << " " << *ptr << endl;

   // Assign 100 to the location pointed to by ptr
   // This will actually assign 100 to x.
   *ptr = 100;

   // Use both x and ptr to display the value in x
   cout << "Once again, here is the value in x:\n";
   cout << x << " " << *ptr << endl;

   return 0;
}
```

### Program Output

Here is the value in x, printed twice:
25 25
Once again, here is the value in x:
100 100

Every time the expression *ptr appears in Program 10-3, the program indirectly uses the variable x. The following cout statement displays the value in x twice:

```
cout << x << " " << *ptr << endl;
```

And the following statement stores 100 in x:

```
*ptr = 100;
```

With the indirection operator, ptr can be used to indirectly access the variable it is pointing to. Program 10-4 demonstrates that pointers can point to different variables.

