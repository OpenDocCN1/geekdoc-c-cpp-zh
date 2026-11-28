
```
double profit;
char ch;

int main()
{
    // Print address of each variable
    // The cast to long makes addresses print in decimal
    // rather than in hexadecimal
    cout << "Address of letter is: " 
         << long(&letter) << endl;
    cout << "Address of number is: " 
         << long(&number) << endl;
    cout << "Address of amount is: " 
         << long(&amount) << endl;
    cout << "Address of profit is: " 
         << long(&profit) << endl;
    cout << "Address of ch is: " 
         << long(&ch) << endl;

    return 0;
}
```

```
Program Output
Address of letter is: 4468752
Address of number is: 4468754
Address of amount is: 4468756
Address of profit is: 4468760
Address of ch is: 4468768
```

The value &amount specifies the location of the variable amount in the computer's memory: in a sense, it points to amount. A value that represents the address of a memory location, or holds the address of some variable, is called a pointer.

## 10.2 Pointer Variables

CONCEPT: A pointer variable is a variable that holds addresses of memory locations.

Like other data values, memory addresses, or pointer values, can be stored in variables of the appropriate type. A variable that stores an address is called a pointer variable, but is often simply referred to as just a pointer. The definition of a pointer variable, say ptr, must specify the type of data that ptr will point to. Here is an example:

![](img/b0fd593dc94af7459b788a558d2ae110_681_0.png)

```
int *ptr;
```

The asterisk before the variable name indicates that ptr is a pointer variable, and the int data type indicates that ptr can only be used to point to, or hold addresses of, integer variables. This definition is read as “ptr is a pointer to int.” It is also useful to think of “ptr as the “variable that ptr points to.” With this view, the definition of ptr just given can be read as “the variable that ptr points to has type int.” Because the asterisk (*) allows you to pass from a pointer to the variable being pointed to, it is called the indirection operator.

Some programmers prefer to declare pointers with the asterisk next to the type name, rather than the variable name. For example, the declaration shown above could be written as:

```
int* ptr;
```

This style of declaration might visually reinforce the fact that ptr’s data type is not int but pointer-to-int. Both declaration styles are correct.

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

### Figure 10-2

![](img/b0fd593dc94af7459b788a558d2ae110_682_0.png)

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
   int x = 25;     // int variable
   int *ptr;       // Pointer variable, can point to an int
   ptr = &x;       // Store the address of x in ptr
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

```
Here is the value in x, printed twice:
25 25
Once again, here is the value in x:
100 100
```

Every time the expression *ptr appears in Program 10-3, the program indirectly uses the variable x. The following cout statement displays the value in x twice:

```
cout << x << " " << *ptr << endl;
```

And the following statement stores 100 in x:

```
*ptr = 100;
```

With the indirection operator, ptr can be used to indirectly access the variable it is pointing to. Program 10-4 demonstrates that pointers can point to different variables.

### Program 10-4

```
// This program demonstrates the ability of a pointer to
// point to different variables.
#include <iostream>
using namespace std;

int main()
{
   int x = 25, y = 50, z = 75;   // Three int variables
   int *ptr;                     // Pointer variable

   // Display the contents of x, y, and z
   cout << "Here are the values of x, y, and z:\n";
   cout << x << " " << y << " " << z << endl;

   // Use the pointer to manipulate x, y, and z

   ptr = &x;    // Store the address of x in ptr
   *ptr *= 2;   // Multiply value in x by 2
   ptr = &y;    // Store the address of y in ptr
   *ptr *= 2;   // Multiply value in y by 2
   ptr = &z;    // Store the address of z in ptr
   *ptr *= 2;   // Multiply value in z by 2

   // Display the contents of x, y, and z
   cout << "Once again, here are the values "
        << "of x, y, and z:\n";
   cout << x << " " << y << " " << z << endl;
   return 0;
}
```

### Program Output

Here are the values of x, y, and z:
25 50 75
Once again, here are the values of x, y, and z:
50 100 150

![](img/b0fd593dc94af7459b788a558d2ae110_684_0.png)

> NOTE: So far you've seen three different uses of the asterisk in C++:
> - As the multiplication operator, in statements such as
>   distance = speed * time;
> - In the definition of a pointer variable, such as
>   int *ptr;
> - As the indirection operator, in statements such as
>   *ptr = 100;

## 10.3 The Relationship Between Arrays and Pointers

**CONCEPT:** Array names can be used as pointer constants, and pointers can be used as array names.

You learned earlier that an array name, without brackets and a subscript, actually represents the starting address of the array. This means that an array name is really a pointer. Program 10-5 illustrates this by showing an array name being used with the indirection operator.

### Program 10-5

```cpp
// This program shows an array name being dereferenced with the *
// operator.
#include <iostream>
using namespace std;

int main()
{
   short numbers[] = {10, 20, 30, 40, 50};

   cout << "The first element of the array is ";
   cout << *numbers << endl;
   return 0;
}
```

### Program Output

The first element of the array is 10

Because numbers works like a pointer to the starting address of the array in Program 10-5, the first element is retrieved when numbers is dereferenced. So, how could the entire contents of an array be retrieved using the indirection operator? Remember, array elements are stored together in memory, as illustrated in Figure 10-3.

![](img/b0fd593dc94af7459b788a558d2ae110_685_0.png)

It makes sense that if numbers is the address of numbers[0], values could be added to numbers to get the addresses of the other elements in the array. It's important to know, however, that pointers do not work like regular variables when used in mathematical statements. In C++, when you add a value to a pointer, you are actually adding that value times the size of the data type being referenced by the pointer. In other words,
