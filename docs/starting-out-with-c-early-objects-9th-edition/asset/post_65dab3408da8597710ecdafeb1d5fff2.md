
### Passing a Non-Constant Argument into a Pointer to a Constant

Although a constant's address can be passed only to a pointer to const, a pointer to const can also receive the address of a non-constant item. For example, look at Program 10-13.

```
Program 10-13

1 // This program demonstrates a pointer to const parameter
2 #include <iostream>
3 using namespace std;
4
5 void displayValues(const int *numbers, int size);
6
7 int main()
8 {
9 // Array sizes
10 const int SIZE = 6;
11
12 // Define an array of const ints
13 const int array1[SIZE] = { 1, 2, 3, 4, 5, 6 };
14
15 // Define an array of non-const ints
16 int array2[SIZE] = { 2, 4, 6, 8, 10, 12 };
17
18 // Display the contents of the const array
19 displayValues(array1, SIZE);
20
21 // Display the contents of the non-const array
22 displayValues(array2, SIZE);
23
24 return 0;
25 }
26
27 /*************************************************************
28 * The displayValues function uses a pointer to              *
29 * parameter to display the contents of an array.            *
30 *************************************************************/
31
32 void displayValues(const int *numbers, int size)
33 {
34 // Display all the values
35 for (int count = 0; count < size; count++)
36 {
37 cout << *(numbers + count) << " ";
38 }
39 cout << endl;
40 }
```

```
Program Output
1 2 3 4 5 6
2 4 6 8 10 12
```

### Constant Pointers

In the previous section we discussed pointers to const, that is, pointers that point to const data. You can also use the const keyword to define a constant pointer. Here is the difference between a pointer to const and a const pointer:

- A pointer to const points to a constant item. The data that the pointer points to cannot change, but the pointer itself can change.
- With a const pointer, it is the pointer itself that is constant. Once the pointer is initialized with an address, it cannot point to anything else.

The following code shows an example of a const pointer.

```
int value = 22;
int * const ptr = &value;
```

Notice in the definition of ptr that the word const appears after the asterisk. This means that ptr is a const pointer. This is illustrated in Figure 10-7. In the code, ptr is initialized with the address of the value variable. Because ptr is a constant pointer, a compiler error will result if we write code that makes ptr point to anything else. An error will not result, however, if we use ptr to change the contents of value. This is because value is not constant, and ptr is not a pointer to const.

![](img/b0fd593dc94af7459b788a558d2ae110_702_0.png)

Constant pointers must be initialized with a starting value, as shown in the previous example code. If a constant pointer is used as a function parameter, the parameter will be initialized with the address that is passed as an argument into it and cannot be changed to point to anything else while the function is executing. Here is an example that attempts to violate this rule:

```
void setToZero(int * const ptr)
{
    ptr = 0; // ERROR!! Cannot change the contents of ptr.
}
```

### Constant Pointers to Constants

So far, when using const with pointers we've seen pointers to constants and we've seen constant pointers. You can also have constant pointers to constants. For example, look at the following code:

```
int value = 22;
const int * const ptr = &value;
```

In this code ptr is a const pointer to a const int. Notice the word const appears before int, indicating that ptr points to a const int, and it appears after the asterisk, indicating that ptr is a constant pointer. This is illustrated in Figure 10-8.

![](img/b0fd593dc94af7459b788a558d2ae110_703_0.png)

In the code, ptr is initialized with the address of value. Because ptr is a const pointer, we cannot write code that makes ptr point to anything else. Because ptr is a pointer to const, we cannot use it to change the contents of value. The following code shows one more example of a const pointer to a const. This is another version of the displayValues function in Program 10-13.

```
void displayValues(const int * const numbers, int size)
{
   // Display all the values.
   for (int count = 0; count < size; count++)
   {
      cout << *(numbers + count) << " ";
   }
   cout << endl;
}
```

In this code, the parameter numbers is a const pointer to a const int. Although we can call the function with different arguments, the function itself cannot change what numbers points to, and it cannot use numbers to change the contents of an argument.

## 10.9 Focus on Software Engineering: Dynamic Memory Allocation

> CONCEPT: Variables may be created and destroyed while a program is running.

As long as you know how many variables you will need during the execution of a program, you can define those variables up front. For example, a program to calculate the area of a rectangle will need three variables: one for the rectangle’s length, one for the rectangle’s width, and one to hold the area. If you are writing a program to compute the payroll for 30 employees, you’ll probably create an array of 30 elements to hold the amount of pay for each person.

But what about those times when you don’t know how many variables you need? For instance, suppose you want to write a test-averaging program that will average any number of tests. Obviously, the program would be very versatile, but how do you store the individual test scores in memory if you don’t know how many variables to define? Quite simply, you allow the program to create its own variables “on the fly.” This is called dynamic memory allocation and is only possible through the use of pointers.

To dynamically allocate memory means that a program, while running, asks the computer to set aside a chunk of unused memory large enough to hold a variable of a specific data type. Let’s say a program needs to create an integer variable. It will make a request to the computer that it allocate enough bytes to store an int. When the computer fills this request, it finds and sets aside a chunk of unused memory large enough for the variable. It then gives the program the starting address of the chunk of memory. The program can only access the newly allocated memory through its address, so a pointer is required to use those bytes.

The way a C++ program requests dynamically allocated memory is through the new operator. Assume a program has a pointer to an int defined as

```
int *iptr = nullptr;
```

You can use the new operator to dynamically allocate an integer variable and assign the address of the newly allocated variable to iptr like this:

```
iptr = new int;
```

The operand of the new operator is the data type of the variable being created. This is illustrated in Figure 10-9. Once the statement executes, iptr will contain the address of the newly allocated memory. A value may be stored in this new variable by dereferencing the pointer:

```
*iptr = 25;
```

Figure 10-9

![](img/b0fd593dc94af7459b788a558d2ae110_705_0.png)

Any other operation may be performed on the new variable by simply using the dereferenced pointer. Here are some example statements:

```
cout << *iptr;    // Display the contents of the new variable.
cin >> *iptr;     // Let the user input a value.
total += *iptr;   // Use the new variable in a computation.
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

Every call to new allocates storage from a special area of the program's memory called the heap. If a program makes a lot of requests for dynamic memory, the heap will eventually become depleted, and additional calls to new will fail. When this happens, the C++ runtime system will throw a bad_alloc exception to notify the calling program that the requested memory cannot be allocated. An exception is a mechanism for notifying a program that something has gone drastically wrong with the operation that
