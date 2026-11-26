

### Analysis

此处的关键步骤在第 14 行，用户输入的年龄被保存在指针 `pointsToAge` 所存储的位置。第 19 行显示变量 `dogsAge`，显示的是你通过指针存储的值。这是因为 `pointsToAge` 指向 `dogsAge`，如第 8 行初始化所示。对存储 `dogsAge` 的内存位置（即 `pointsToAge` 指向的位置）所做的任何更改，无论使用哪一个，都会在另一个中体现出来。

## 指针的大小是多少？

你已经了解，指针本质上是一个包含内存地址的变量。因此，无论指向的类型是什么，指针的内容都是一个地址——即一个数字。地址的长度（即存储它所需的字节数）对于给定系统是一个常量。因此，指针的大小取决于程序编译所使用的编译器和操作系统。可以使用运算符 `sizeof()` 来计算此大小。指针的大小 *不* 取决于所指向数据的性质，如清单 8.6 所示。

### Input

### Listing 8.6 Demonstrating That Pointers to Different Types Have the Same Sizes

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     cout << "sizeof fundamental types -" << endl;
6:     cout << "sizeof(char) = " << sizeof(char) << endl;
7:     cout << "sizeof(int) = " << sizeof(int) << endl;
8:     cout << "sizeof(double) = " << sizeof(double) << endl;
9:
10: cout << "sizeof pointers to fundamental types -" << endl;
11: cout << "sizeof(char*) = " << sizeof(char*) << endl;
12: cout << "sizeof(int*) = " << sizeof(int*) << endl;
13: cout << "sizeof(double*) = " << sizeof(double*) << endl;
14:
15: return 0;
16: }
```

### Output

sizeof fundamental types -
sizeof(char) = 1
sizeof(int) = 4
sizeof(double) = 8
sizeof pointers to fundamental types -
sizeof(char*) = 4
sizeof(int*) = 4
sizeof(double*) = 4

### Analysis

输出清楚地表明，尽管 `sizeof(char)` 是 1 字节，`sizeof(double)` 是 8 字节，但 `sizeof(char*)` 和 `sizeof(double*)` 都是 4 字节。这是因为存储地址的指针所消耗的内存量是相同的，无论该地址处的内存包含 1 字节还是 8 字节的数据。

> **注意**
>
> 清单 8.6 中显示指针大小为 4 字节的输出，可能与你在系统上看到的不同。该输出是在使用 32 位编译器编译代码时生成的。如果你使用 64 位编译器并在 64 位系统上运行程序，可能会看到指针变量的大小为 64 位——即 8 字节。

## 动态内存分配

当你编写包含如下数组声明的程序时

```
int myNums[100]; // a static array of 100 integers
```

你的程序会有两个问题：

- 你实际上限制了程序的容量，因为它无法存储超过 100 个数字。
- 在只需要存储 1 个数字但为 100 个数字预留了空间的情况下，你降低了系统的性能。

这些问题之所以存在，是因为如前面声明的数组中的内存分配是静态的，并由编译器固定。

要编写一个能够根据用户需求最优地消耗内存资源的应用程序，你需要使用动态内存分配。这使你在需要更多内存时可以分配更多内存，释放多余的内存。C++ 提供了两个运算符 `new` 和 `delete`，帮助你更好地管理应用程序的内存消耗。指针作为用于包含内存地址的变量，在高效的动态内存分配中起着关键作用。

## 使用运算符 new 和 delete 动态分配和释放内存

你使用 `new` 来分配新的内存块。最常用的 `new` 形式在成功时返回指向请求内存的指针，否则抛出异常。使用 `new` 时，需要指定要为其分配内存的数据类型：

```
Type* pointer = new Type; // request memory for one element
```

你也可以指定要为其分配内存的元素数量（当需要为多个元素分配内存时）：

```
Type* pointer = new Type[numElements]; // request memory for numElements
```

因此，如果需要分配整数，可以使用以下代码：

```
int* pointToAnInt = new int; // get a pointer to an integer
int* pointToNums = new int[10]; // pointer to a block of 10 integers
```

> **注意**
>
> 请注意，`new` 表示内存请求。分配调用不一定总是成功，因为这取决于系统状态和内存资源的可用性。

每次使用 `new` 进行的分配，最终都需要通过 `delete` 进行相应的相反释放：

```
Type* pointer = new Type; // allocate memory
delete pointer; // release memory allocated above
```

当你为多个元素请求内存时，此规则也适用：

```
Type* pointer = new Type[numElements]; // allocate a block
delete[] pointer; // release block allocated above
```

> **注意**
>
> 请注意，使用 `new[]` 分配内存块时使用 `delete[]`，使用 `new` 仅分配单个元素时使用 `delete`。

如果在不再需要已分配的内存后不释放它，那么该内存将保持为你的应用程序保留和分配。这会减少可供应用程序消耗的系统内存量，甚至可能使应用程序的执行变慢。这称为内存泄漏，应不惜一切代价避免。

清单 8.7 演示了动态内存分配和释放。

### Input

### Listing 8.7 Accessing Memory Allocated Using new via the * Operator and Releasing It

### Using delete

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5: // Request for memory space for an int
6: int* pointsToAnAge = new int;
7:
8: // Use the allocated memory to store a number
9: cout << "Enter your dog's age: ";
10: cin >> *pointsToAnAge;
11:
12: // Use indirection operator* to access value
13: cout << "Age " << *pointsToAnAge << " is stored at 0x"
14: << hex << pointsToAnAge << endl;
15:
16: delete pointsToAnAge; // release memory
17:
18: return 0;
19: }
```

### Output

Enter your dog's age: 9
Age 9 is stored at 0x00338120

### Analysis

第 6 行演示了使用运算符 `new` 请求存储整数的空间，你计划在此存储用户输入的狗的年龄。请注意，`new` 返回一个指针，这就是它被赋值给指针的原因。用户输入的年龄在第 10 行使用 `cin` 和解引用运算符（`*`）存储在新分配的内存中。第 13 行再次使用解引用运算符（`*`）显示此存储的值，第 14 行显示存储该值的内存地址。请注意，第 14 行中 `pointsToAnAge` 包含的地址仍然是第 6 行 `new` 返回的地址，未发生变化。

> **警告**
>
> `delete` 运算符不能对指针中包含的每个地址调用。相反，它只能对由 `new` 返回的地址调用。
>
> 因此，清单 8.5 中的指针包含有效地址，但不应使用 `delete` 释放，因为这些地址不是通过调用 `new` 返回的。

请注意，当你使用 `new[]` 为一系列元素分配内存时，需要使用 `delete[]` 释放，如清单 8.8 所示。

### Input

### Listing 8.8 Allocating Memory Using new[] and Releasing It Using delete[]

```
0: #include <iostream>
1: #include <string>
2: using namespace std;
3:
4: int main()
5: {
6:   cout << "How many integers shall I reserve memory for?" << endl;
7:   int numEntries = 0;
8:   cin >> numEntries;
9:
10:   int* myNumbers = new int[numEntries];
11:
12:   cout << "Memory allocated at: 0x" << myNumbers << hex << endl;
13:   // de-allocate before exiting
14:   delete[] myNumbers;
15:
16:   return 0;
17: }
18: 
```

### Output

How many integers shall I reserve memory for?
5001
Memory allocated at: 0x00C71578

### Analysis

本清单中最重要的行是第 10 行和第 15 行，分别使用 `new[]` 和 `delete[]` 运算符。与清单 8.7 不同的是，此示例动态分配了一块可以容纳用户请求的任意数量整数的内存。输出显示为 5001 个整数请求了空间。在另一次运行中，可能是 20 或 55000。该程序在每次执行时都会根据用户输入分配不同数量的内存。对于元素数组的此类分配，需要配对释放，然后使用 `delete[]` 来释放内存。

