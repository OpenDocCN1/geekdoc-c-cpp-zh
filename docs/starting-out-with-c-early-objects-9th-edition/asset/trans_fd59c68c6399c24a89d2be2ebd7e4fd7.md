

### 将非常量参数传递给指向常量的指针

Although a constant's address can be passed only to a pointer to const, a pointer to const can also receive the address of a non-constant item. For example, look at Program 10-13.

虽然常量的地址只能传递给指向常量的指针，但指向常量的指针也可以接收非常量项的地址。例如，请参阅程序10-13。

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

### 常量指针

In the previous section we discussed pointers to const, that is, pointers that point to const data. You can also use the const keyword to define a constant pointer. Here is the difference between a pointer to const and a const pointer:

在上一节中，我们讨论了指向常量的指针，即指向常量数据的指针。你也可以使用const关键字来定义常量指针。以下是指向常量的指针与常量指针之间的区别：

- A pointer to const points to a constant item. The data that the pointer points to cannot change, but the pointer itself can change.
- With a const pointer, it is the pointer itself that is constant. Once the pointer is initialized with an address, it cannot point to anything else.

- 指向常量的指针指向一个常量项。指针所指向的数据不能更改，但指针本身可以更改。
- 对于常量指针，指针本身是常量的。一旦指针用地址初始化，它就不能再指向其他任何内容。

The following code shows an example of a const pointer.

以下代码展示了常量指针的示例。

```
int value = 22;
int * const ptr = &value;
```

Notice in the definition of ptr that the word const appears after the asterisk. This means that ptr is a const pointer. This is illustrated in Figure 10-7. In the code, ptr is initialized with the address of the value variable. Because ptr is a constant pointer, a compiler error will result if we write code that makes ptr point to anything else. An error will not result, however, if we use ptr to change the contents of value. This is because value is not constant, and ptr is not a pointer to const.

请注意，在ptr的定义中，const关键字出现在星号之后。这意味着ptr是一个常量指针。如图10-7所示。在代码中，ptr用value变量的地址进行初始化。因为ptr是一个常量指针，如果我们编写代码使ptr指向其他任何内容，将导致编译器错误。但是，如果我们使用ptr来更改value的内容，则不会出现错误。这是因为value不是常量，而ptr不是指向常量的指针。

![](img/b0fd593dc94af7459b788a558d2ae110_702_0.png)

Constant pointers must be initialized with a starting value, as shown in the previous example code. If a constant pointer is used as a function parameter, the parameter will be initialized with the address that is passed as an argument into it and cannot be changed to point to anything else while the function is executing. Here is an example that attempts to violate this rule:

常量指针必须用一个起始值进行初始化，如上一示例代码所示。如果常量指针用作函数参数，则该参数将用作为参数传递给它的地址进行初始化，并且在函数执行期间不能更改为指向其他任何内容。以下是一个试图违反此规则的示例：

```
void setToZero(int * const ptr)
{
    ptr = 0; // ERROR!! Cannot change the contents of ptr.
}
```

### 指向常量的常量指针

So far, when using const with pointers we've seen pointers to constants and we've seen constant pointers. You can also have constant pointers to constants. For example, look at the following code:

到目前为止，在将const与指针一起使用时，我们已经看到了指向常量的指针和常量指针。你也可以拥有指向常量的常量指针。例如，请参阅以下代码：

```
int value = 22;
const int * const ptr = &value;
```

In this code ptr is a const pointer to a const int. Notice the word const appears before int, indicating that ptr points to a const int, and it appears after the asterisk, indicating that ptr is a constant pointer. This is illustrated in Figure 10-8.

在此代码中，ptr是指向const int的常量指针。请注意，const一词出现在int之前，表示ptr指向一个const int，并且出现在星号之后，表示ptr是一个常量指针。如图10-8所示。

![](img/b0fd593dc94af7459b788a558d2ae110_703_0.png)

In the code, ptr is initialized with the address of value. Because ptr is a const pointer, we cannot write code that makes ptr point to anything else. Because ptr is a pointer to const, we cannot use it to change the contents of value. The following code shows one more example of a const pointer to a const. This is another version of the displayValues function in Program 10-13.

在代码中，ptr用value的地址进行初始化。因为ptr是一个常量指针，我们无法编写使ptr指向其他任何内容的代码。因为ptr是指向常量的指针，我们无法使用它来更改value的内容。以下代码展示了指向常量的常量指针的另一个示例。这是程序10-13中displayValues函数的另一个版本。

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

在此代码中，参数numbers是指向const int的常量指针。虽然我们可以使用不同的参数调用该函数，但函数本身无法更改numbers所指向的内容，也无法使用numbers来更改参数的内容。

## 10.9 软件工程聚焦：动态内存分配

> CONCEPT: Variables may be created and destroyed while a program is running.

> 概念：程序运行期间可以创建和销毁变量。

As long as you know how many variables you will need during the execution of a program, you can define those variables up front. For example, a program to calculate the area of a rectangle will need three variables: one for the rectangle’s length, one for the rectangle’s width, and one to hold the area. If you are writing a program to compute the payroll for 30 employees, you’ll probably create an array of 30 elements to hold the amount of pay for each person.

只要你知道程序执行期间需要多少个变量，就可以预先定义这些变量。例如，一个计算矩形面积的程序需要三个变量：一个用于矩形的长度，一个用于矩形的宽度，还有一个用于保存面积。如果你正在编写一个计算30名员工工资的程序，你可能会创建一个包含30个元素的数组来保存每个人的工资金额。

But what about those times when you don’t know how many variables you need? For instance, suppose you want to write a test-averaging program that will average any number of tests. Obviously, the program would be very versatile, but how do you store the individual test scores in memory if you don’t know how many variables to define? Quite simply, you allow the program to create its own variables “on the fly.” This is called dynamic memory allocation and is only possible through the use of pointers.

但是，如果你不知道需要多少个变量，该怎么办呢？例如，假设你想编写一个测试平均分程序，它可以计算任意数量测试的平均分。显然，该程序会非常通用，但如果你不知道要定义多少个变量，如何在内存中存储各个测试分数呢？很简单，你允许程序“即时”创建自己的变量。这称为动态内存分配，并且只有通过使用指针才能实现。

To dynamically allocate memory means that a program, while running, asks the computer to set aside a chunk of unused memory large enough to hold a variable of a specific data type. Let’s say a program needs to create an integer variable. It will make a request to the computer that it allocate enough bytes to store an int. When the computer fills this request, it finds and sets aside a chunk of unused memory large enough for the variable. It then gives the program the starting address of the chunk of memory. The program can only access the newly allocated memory through its address, so a pointer is required to use those bytes.

动态分配内存意味着程序在运行时请求计算机预留出一块足够大的未使用内存，以容纳特定数据类型的变量。假设程序需要创建一个整型变量。它会向计算机发出请求，要求分配足够的字节来存储一个int。当计算机满足此请求时，它会找到并预留出一块足够大的未使用内存来容纳该变量。然后，它将该内存块的起始地址提供给程序。程序只能通过地址访问新分配的内存，因此需要一个指针来使用这些字节。

The way a C++ program requests dynamically allocated memory is through the new operator. Assume a program has a pointer to an int defined as

C++程序请求动态分配内存的方式是通过new运算符。假设程序有一个定义为指向int的指针：

```
int *iptr = nullptr;
```

You can use the new operator to dynamically allocate an integer variable and assign the address of the newly allocated variable to iptr like this:

你可以使用new运算符动态分配一个整型变量，并将新分配变量的地址赋值给iptr，如下所示：

```
iptr = new int;
```

The operand of the new operator is the data type of the variable being created. This is illustrated in Figure 10-9. Once the statement executes, iptr will contain the address of the newly allocated memory. A value may be stored in this new variable by dereferencing the pointer:

new运算符的操作数是正在创建的变量的数据类型。如图10-9所示。语句执行后，iptr将包含新分配内存的地址。可以通过解引用指针将值存储在这个新变量中：

```
*iptr = 25;
```

Figure 10-9

图10-9

![](img/b0fd593dc94af7459b788a558d2ae110_705_0.png)

Any other operation may be performed on the new variable by simply using the dereferenced pointer. Here are some example statements:

可以通过简单地使用解引用指针对新变量执行任何其他操作。以下是一些示例语句：

```
cout << *iptr;    // Display the contents of the new variable.
cin >> *iptr;     // Let the user input a value.
total += *iptr;   // Use the new variable in a computation.
```

Although these statements illustrate the use of the new operator, there's little purpose in dynamically allocating a single variable. A more practical use of the new operator is to dynamically create an array. Here is an example of how a 100-element array of integers may be allocated:

虽然这些语句说明了new运算符的用法，但动态分配单个变量的目的不大。new运算符更实际的用途是动态创建数组。以下是如何分配一个包含100个元素的整型数组的示例：

```
iptr = new int[100];
```

Once the array is created, the pointer may be used with subscript notation to access it. For instance, the following loop could be used to store the value 1 in each element:

创建数组后，可以使用下标表示法通过指针访问它。例如，可以使用以下循环将值1存储在每个元素中：

```
for (int count = 0; count < 100; count++)
    iptr[count] = 1;
```

Every call to new allocates storage from a special area of the program's memory called the heap. If a program makes a lot of requests for dynamic memory, the heap will eventually become depleted, and additional calls to new will fail. When this happens, the C++ runtime system will throw a bad_alloc exception to notify the calling program that the requested memory cannot be allocated. An exception is a mechanism for notifying a program that something has gone drastically wrong with the operation that

每次调用new都会从程序内存的一个称为堆的特殊区域分配存储空间。如果程序发出大量动态内存请求，堆最终会耗尽，对new的进一步调用将失败。当这种情况发生时，C++运行时系统将抛出bad_alloc异常，以通知调用程序无法分配请求的内存。异常是一种机制，用于通知程序操作出了严重错误，该操作

