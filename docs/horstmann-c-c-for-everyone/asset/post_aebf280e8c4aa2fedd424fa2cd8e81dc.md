
```cpp
int* p = &a;
int* q = &b;
*p = *q;
cout << a << " " << b << endl;
```

3. Consider this set of statements. What is printed?

```cpp
int a = 15;
int* p = &a;
int* q = &a;
cout << *p + *q << endl;
```

4. Consider this set of statements. What is printed?

```cpp
int a = 15;
int* p = &a;
int* q = &a;
*p = *p + 10;
cout << *q << endl;
```

5. Consider this set of statements. What is printed?

```cpp
int a = 15;
int* p = &a;
cout << *p << " " << *p << endl;
```

**Practice It** Now you can try these exercises at the end of the chapter: R7.1, R7.2, R7.4.

![](img/a735f9b626e35f219906b2e4385b73b7_340_0.png)

## Confusing Pointers with the Data to Which They Point

A pointer is a memory address—a number that tells where a value is located in memory. It is a common error to confuse the pointer with the variable to which it points:

```cpp
double* account_pointer = &joint_account;
account_pointer = 1000; // Error
```

The assignment statement does not set the joint account balance to 1000. Instead, it sets the pointer to point to memory address 1000. The pointer account_pointer only describes where the joint account variable is, and it almost certainly is not located at address 1000. Most compilers will report an error for this assignment.

To actually access the variable, use *account_pointer:

```cpp
*account_pointer = 1000; // OK
```

![](img/a735f9b626e35f219906b2e4385b73b7_340_1.png)

## Use a Separate Definition for Each Pointer Variable

It is legal in C++ to define multiple variables together, like this:

```cpp
int i = 0, j = 1;
```

This style is confusing when used with pointers:

```cpp
double* p, q;
```

The * associates only with the first variable. That is, p is a double* pointer, and q is a double value. To avoid any confusion, it is best to define each pointer variable separately:

```cpp
double* p;
double* q;
```

## Special Topic 7.1

### Pointers and References

![](img/a735f9b626e35f219906b2e4385b73b7_341_0.png)

In Section 5.9, you saw how reference parameters enable a function to modify variables that are passed as arguments. Here is an example of a function with a reference parameter:

```cpp
void withdraw(double& balance, double amount)
{
   if (balance >= amount)
   {
      balance = balance - amount;
   }
}
```

If you call
withdraw(harrys_checking, 1000);
then $1000 is withdrawn from harrys_checking, provided that sufficient funds are available.

You can use pointers to achieve the same effect:

```cpp
void withdraw(double* balance, double amount)
{
   if (*balance >= amount)
   {
      *balance = *balance - amount;
   }
}
```

However, then you need to call the function with the _address_ of the account:

```cpp
withdraw(&harrys_checking, 1000);
```

These solutions are equivalent. Behind the scenes, the compiler translates reference parameters into pointers.

## 7.2 Arrays and Pointers

Pointers are particularly useful for understanding the peculiarities of arrays. In the following sections, we describe the relationship between arrays and pointers in C++.

### 7.2.1 Arrays as Pointers

Consider this declaration of an array:

```cpp
int a[10];
```

The name of an array variable is a pointer to the starting element of the array.

As you know, a[3] denotes an array element. The array name without brackets denotes a pointer to the starting element (see Figure 3).
You can capture that pointer in a variable:

```cpp
int* p = a; // Now p points to a[0]
```

You can also use the array name as a pointer in expressions. The statement `cout << *a;`
has the same effect as the statement
`cout << a[0];`

![](img/a735f9b626e35f219906b2e4385b73b7_342_0.png)

### 7.2.2 Pointer Arithmetic

Pointer arithmetic means adding an integer offset to an array pointer. When you add an integer offset to a pointer that skips past the given number of elements.

Pointers into arrays support *pointer arithmetic*. You can add an integer offset to the pointer to point to another array location. For example, suppose p points to the beginning of an array:

```cpp
double a[10];
double * p = a;
```

Then the expression

p + 3

is a pointer to the array element with index 3, and

*(p + 3)

is that array element.

As you saw in the preceding section, we can use the array name as a pointer. That is, a + 3 is a pointer to the array element with index 3, and *(a + 3) has exactly the same meaning as a[3].

In fact, for any integer n, it is true that

a[n] is the same as *(a + n)

The array/pointer duality laws states that a[n] is identical to *(a + n), where a is a pointer into an array and n is an integer offset.

This relationship is called the *array/pointer duality law*.

This law explains why all C++ arrays start with an index of zero. The pointer a (or a + 0) points to the starting element of the array. That element must therefore be a[0]. To better understand pointer arithmetic, let's again pretend that we know actual memory addresses. Suppose the array starts at address 20300. The array contains ten values of type double. A double value occupies 8 bytes of memory. Therefore, the array occupies 80 bytes, from 20300 to 20379. The starting value is located at address 20300, the next one at address 20308, and so on (see Figure 3). For example, the value of a + 3 is 20300 + 3 x 8 = 20324. (In general, if p is a pointer to a type T, then the address p + n is obtained by adding n x the size of a T value to the address p.)

Table 2 on page 317 shows pointer arithmetic and the array/pointer duality using this example.

### 7.2.3 Array Parameter Variables are Pointers

Once you understand the connection between arrays and pointers, it becomes clear why array parameter variables are different from other parameter types. As an example, consider this function that computes the sum of all values in an array:

```cpp
double sum(double a[], int size)
{
    double total = 0;
    for (int i = 0; i < size; i++)
    {
        total = total + a[i];
    }
    return total;
}
```

Here is a call to the function (see Figure 4):

```cpp
double data[10];
... // Initialize data
double s = sum(data, 10);
```

When passing an array to a function, only the starting address is passed.

The value data is passed to the sum function. It is actually a pointer of type double*, pointing to the starting element of the array. One would therefore expect that the function is declared as

```cpp
double sum(double* a, int size)
```

However, if you look closely at the function definition, you will see that the parameter variable is declared as an array with empty bounds:

```cpp
double sum(double a[], int size)
```

As viewed by the C++ compiler, these parameter declarations are completely equivalent. The [] notation is "syntactic sugar" for declaring a pointer. (Computer scientists use the term "syntactic sugar" to describe a notation that is easy to read for humans and that masks a complex implementation detail.) The array notation gives human

![](img/a735f9b626e35f219906b2e4385b73b7_343_0.png)

**Figure 4** Passing an Array to a Function

| Expression | Value | Comment |
|---|---|---|
| a | 20300 | The starting address of the array, here assumed to be 20300. |
| *a | 0 | The value stored at that address. (The array contains values 0, 1, 4, 9, ....) |
| a + 1 | 20308 | The address of the next double value in the array. A double occupies 8 bytes. |
| a + 3 | 20324 | The address of the element with index 3, obtained by skipping past 3 x 8 bytes. |
| *(a + 3) | 9 | The value stored at address 20324. |
| a[3] | 9 | The same as *(a + 3) by array/pointer duality. |
| *a + 3 | 3 | The sum of *a and 3. Since there are no parentheses, the * refers only to a. |
| &a[3] | 20324 | The address of the element with index 3, the same as a + 3. |

readers the illusion that an entire array is passed to the function, but in fact the function receives only the starting address for the array.

Now consider this statement in the body of the function:
total = total + a[i];

The C++ compiler considers a to be a pointer, not an array. The expression a[i] is syntactic sugar for *(a + i). That expression denotes the storage location that is i elements away from the address stored in the variable a. Figure 4 shows how a[i] is accessed when i is 3.

You can now understand why it is always necessary to pass the size of the array. The function receives a single memory address, which tells it where the array starts. That memory address enables the function to locate the values in the array. But the function also needs to know where to stop.

![](img/a735f9b626e35f219906b2e4385b73b7_344_0.png)

For Self Checks 6–9, draw the array and pointer as in Figure 3. Assume a starting address (20300 will work fine), and assume that each int value occupies 4 bytes.

- 6. What is the contents of the array a after these statements?
  ```cpp
  int a[] = { 2, 3, 5 };
  int* p = a;
  p++;
  *p = 0;
  ```

- 7. What is the contents of the array a after these statements?
  ```cpp
  int a[] = { 2, 3, 5 };
  int* p = a + 1;
  *(p + 1) = 0;
  *(p - 1) = 0;
  ```

- 8. What is the contents of the array a after these statements?
  ```cpp
  int a[] = { 2, 3, 5 };
  int* p = a + 2;
  int* q = a + 2;
  ```
