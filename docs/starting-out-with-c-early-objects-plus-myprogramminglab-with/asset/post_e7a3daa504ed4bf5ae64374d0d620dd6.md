
## Program 10-13 (continued)

```
// Display the contents of the non-const array
displayValues(array2, SIZE);
return 0;
}
//***************************************************************
// The displayValues function uses a pointer to *
// parameter to display the contents of an array. *
//***************************************************************
void displayValues(const int *numbers, int size)
{
    // Display all the values
    for (int count = 0; count < size; count++)
    {
        cout << *(numbers + count) << " ";
    }
    cout << endl;
}
```

## Program Output

```
1 2 3 4 5 6
2 4 6 8 10 12
```

> NOTE: When writing a function that uses a pointer parameter, and the function is not intended to change the data the parameter points to, it is always a good idea to make the parameter a pointer to const. Not only will this protect you from writing code in the function that accidentally changes the argument, but the function will be able to accept the addresses of both constant and non-constant arguments.

## Constant Pointers

In the previous section we discussed pointers to const. That is, pointers that point to const data. You can also use the const keyword to define a constant pointer. Here is the difference between a pointer to const and a const pointer:

- A pointer to const points to a constant item. The data that the pointer points to cannot change, but the pointer itself can change.
- With a const pointer, it is the pointer itself that is constant. Once the pointer is initialized with an address, it cannot point to anything else.

The following code shows an example of a const pointer.

```
int value = 22;
int * const ptr = &value;
```

Notice in the definition of ptr the word const appears after the asterisk. This means that ptr is a const pointer. This is illustrated in Figure 10-7. In the code, ptr is initialized with the address of the value variable. Because ptr is a constant pointer, a compiler error will result if we write code that makes ptr point to anything else. An error will not result, however, if we use ptr to change the contents of value. This is because value is not constant, and ptr is not a pointer to const.

### Figure 10-7

![](img/9245f44394d422ccff065269d9e9978e_686_0.png)

Constant pointers must be initialized with a starting value, as shown in the previous example code. If a constant pointer is used as a function parameter, the parameter will be initialized with the address that is passed as an argument into it and cannot be changed to point to anything else while the function is executing. Here is an example that attempts to violate this rule:

```
void setToZero(int * const ptr)
{
    ptr = 0; // ERROR!! Cannot change the contents of ptr.
}
```

This function's parameter, ptr, is a const pointer. It will not compile because we cannot have code in the function that changes the contents of ptr. However, ptr does not point to a const, so we can have code that changes the data that ptr points to. Here is an example of the function that will compile:

```
void setToZero(int * const ptr)
{
    *ptr = 0;
}
```

Although the parameter is const pointer, we can call the function multiple times with different arguments. The following code will successfully pass the addresses of x, y, and z to the setToZero function:

```
int x, y, z;
// Set x, y, and z to 0.
setToZero(&x);
setToZero(&y);
setToZero(&z);
```

## Constant Pointers to Constants

So far, when using const with pointers we've seen pointers to constants and we've seen constant pointers. You can also have constant pointers to constants. For example, look at the following code:

```
int value = 22;
const int * const ptr = &value;
```

In this code ptr is a const pointer to a const int. Notice the word const appears before int, indicating that ptr points to a const int, and it appears after the asterisk, indicating that ptr is a constant pointer. This is illustrated in Figure 10-8.

### Figure 10-8

![](img/9245f44394d422ccff065269d9e9978e_687_0.png)

In the code, ptr is initialized with the address of value. Because ptr is a const pointer, we cannot write code that makes ptr point to anything else. Because ptr is a pointer to const, we cannot use it to change the contents of value. The following code shows one more example of a const pointer to a const. This is another version of the displayValues function in Program 10-13.

```
void displayValues(const int * const numbers, int size)
{
    // Display all the values.
    for (int count = 0; count < size; count++)
        cout << *(numbers + count) << " ";
    cout << endl;
}
```

In this code, the parameter numbers is a const pointer to a const int. Although we can call this function with different arguments, the function itself cannot change what numbers points to, and it cannot use numbers to change the contents of an argument.

## 10.9 Focus on Software Engineering: Dynamic Memory Allocation

CONCEPT: Variables may be created and destroyed while a program is running.

As long as you know how many variables you will need during the execution of a program, you can define those variables up front. For example, a program to calculate the area of a rectangle will need three variables: one for the rectangle's length, one for the rectangle's width, and one to hold the area. If you are writing a program to compute the payroll for 30 employees, you'll probably create an array of 30 elements to hold the amount of pay for each person.

But what about those times when you don't know how many variables you need? For instance, suppose you want to write a test-averaging program that will average any number of tests. Obviously the program would be very versatile, but how do you store the individual test scores in memory if you don't know how many variables to define? Quite simply, you allow the program to create its own variables “on the fly.” This is called dynamic memory allocation and is only possible through the use of pointers.

To dynamically allocate memory means that a program, while running, asks the computer to set aside a chunk of unused memory large enough to hold a variable of a specific data type. Let’s say a program needs to create an integer variable. It will make a request to the computer that it allocate enough bytes to store an int. When the computer fills this request, it finds and sets aside a chunk of unused memory large enough for the variable. It then gives the program the starting address of the chunk of memory. The program can only access the newly allocated memory through its address, so a pointer is required to use those bytes.

The way a C++ program requests dynamically allocated memory is through the new operator. Assume a program has a pointer to an int defined as

```
int *iptr;
```

Here is an example of how this pointer may be used with the new operator:

```
iptr = new int;
```

This statement is requesting that the computer allocate enough memory for a new int variable. The operand of the new operator is the data type of the variable being created. This is illustrated in Figure 10-9. Once the statement executes, iptr will contain the address of the newly allocated memory. A value may be stored in this new variable by dereferencing the pointer:

```
*iptr = 25;
```

### Figure 10-9

![](img/9245f44394d422ccff065269d9e9978e_688_0.png)

Any other operation may be performed on the new variable by simply using the dereferenced pointer. Here are some example statements:

```
cout << *iptr; // Display the contents of the new variable.
cin >> *iptr; // Let the user input a value.
total = *iptr; // Use the new variable in a computation.
```

Although these statements illustrate the use of the new operator, there's little purpose in dynamically allocating a single variable. A more practical use of the new operator is to dynamically create an array. Here is an example of how a 100-element array of integers may be allocated:

```
iptr = new int[100];
```

Once the array is created, the pointer may be used with subscript notation to access it. For instance, the following loop could be used to store the value 1 in each element:

```
for (int count = 0; count < 100; count++)
   iptr[count] = 1;
```

Every call to new allocates storage from a special area of the program's memory called the heap. If a program makes a lot of requests for dynamic memory, the heap will eventually become depleted, and additional calls to new will fail. When this happens, the C++ runtime system will throw a bad_alloc exception to notify the calling program that the requested memory cannot be allocated. An exception is a mechanism for notifying a program that something has gone drastically wrong with the operation that was being executed and that the results of the operation cannot be trusted. The default action of an exception is to force the executing program to terminate.

Older C++ compilers do not throw bad_alloc. Instead, they indicate memory-allocation failure by returning the address 0 (NULL) from the call to new. Memory-allocation code written for these compilers should check the returned address to make sure it is not 0 before using it, as in the following code fragment:

```
// For older versions of C++
iptr = new int[100];
if (iptr == NULL)
{
   cout << "Memory allocation error.";
   exit(1);
}
// Rest of code to use the allocated array
```

A program that has finished using a dynamically allocated block of memory should free the memory and return it to the heap to make it available for future use. This is accomplished by calling the delete operator and passing it the address of the memory to be deallocated. Here is an example of how delete is used to free up a single variable pointed to by iptr:

```
delete iptr;
iptr = 0;
```

If iptr points to a dynamically allocated array, a pair of square brackets must be placed between delete and iptr:

```
delete [] iptr;
iptr = 0;
```
