
使用指针与函数时，重要的是要确保被调用的函数只能修改你希望它修改的参数——而不是其他参数。例如，一个以指针形式传入半径来计算圆面积的函数不应该被允许修改半径。你可以使用关键字 const 来控制函数被允许修改什么、不允许修改什么，如清单 8.10 所示。

### 输入

### 清单 8.10 在计算圆面积中使用 const 关键字

```
0: #include <iostream>
1: using namespace std;
2:
3: void CalcArea(const double* const ptrPi, // const pointer to const data
4:                 const double* const ptrRadius, // i.e. no changes allowed
5:                 double* const ptrArea) // can change data pointed to
6: {
7:     // check pointers for validity before using!
8:     if (ptrPi && ptrRadius && ptrArea)
9:         *ptrArea = (*ptrPi) * (*ptrRadius) * (*ptrRadius);
10: }
11:
12: int main()
13: {
14:     const double Pi = 3.1416;
15:
16:     cout << "Enter radius of circle: ";
17:     double radius = 0;
18:     cin >> radius;
19:
20:     double area = 0;
21:     CalcArea(&Pi, &radius, &area);
22:
23:     cout << "Area is = " << area << endl;
24:
25:     return 0;
26: }
```

### 输出

Enter radius of circle: 10.5
Area is = 346.361

### 分析

第 3 行和第 4 行演示了 `const` 的形式，其中 `ptrRadius` 和 `ptrPi` 均作为“指向常量数据的常量指针”提供，因此指针地址和所指向的数据都不能被修改。在第 5 行声明的 `ptrArea` 显然是用于存储输出的参数，因为指针中包含的值（地址）不能被修改，但所指向的数据可以。第 8 行展示了在使用函数的指针参数之前如何检查其有效性。你不希望函数计算面积，如果调用者不小心将 `NULL` 指针作为三个参数中的任何一个发送，因为这可能导致访问违规，随后引发应用程序崩溃。

## 数组与指针的相似之处

你是否认为清单 8.9 中的代码——指针使用基于零的索引递增以访问内存中的下一个整数——与数组的索引方式有太多相似之处？当你这样声明一个整数数组时：

```
int myNumbers[5];
```

你告诉编译器分配固定数量的内存来容纳五个整数，并给你一个指向该数组第一个元素的指针，该元素由你分配给数组变量的名称标识。换句话说，`myNumbers` 是指向第一个元素 `myNumbers[0]` 的指针。清单 8.11 突出了这种关联。

### 清单 8.11 演示数组变量是指向第一个元素的指针

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   // Static array of 5 integers
6:   int myNumbers[5];
7:
8:   // array assigned to pointer to int
9:   int* pointToNums = myNumbers;
10:
11:   // Display address contained in pointer
12:   cout << "pointToNums = 0x" << hex << pointToNums << endl;
13:
14:   // Address of first element of array
15:   cout << "&myNumbers[0] = 0x" << hex << &myNumbers[0] << endl;
16:
17:   return 0;
18: }
```

pointToNums = 0x004BFE8C
&myNumbers[0] = 0x004BFE8C

### 分析

这个简单的程序演示了数组变量可以赋值给相同类型的指针，如第 9 行所示，基本上证实了数组类似于指针。第 12 行和第 15 行演示了指针中存储的地址与数组中第一个元素（索引为 0）在内存中放置的地址相同。这个程序演示了数组是指向其第一个元素的指针。

如果你需要通过表达式 myNumbers[1] 访问第二个元素，也可以使用指针 pointToNums 并使用语法 *(pointToNums + 1) 来访问它。第三个元素在静态数组中通过使用 myNumbers[2] 访问，第三个元素在动态数组中通过使用语法 *(pointToNums + 2) 访问。

由于数组变量本质上是指针，因此应该可以使用你之前与指针一起使用的解引用运算符 (*) 来处理数组。同样，应该可以使用数组运算符 ([]) 来处理指针，如清单 8.12 所示。

### 输入

### 清单 8.12 使用解引用运算符 (*) 访问数组元素以及将数组运算符 ([]) 用于指针

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:   const int ARRAY_LEN = 5;
6:
7:   // Static array of 5 integers, initialized
8:   int myNumbers[ARRAY_LEN] = {24, -1, 365, -999, 2011};
9:
10:// Pointer initialized to first element in array
11: int* pointToNums = myNumbers;
12:
13: cout << "Display array using pointer syntax, operator*" << endl;
14: for (int index = 0; index < ARRAY_LEN; ++index)
15:   cout << "Element " << index << " = " << *(myNumbers + index) << endl;
16: cout << "Display array using ptr with array syntax, operator[]" << endl;
17: for (int index = 0; index < ARRAY_LEN; ++index)
18:   cout << "Element " << index << " = " << pointToNums[index] << endl;
19:
20: return 0;
21: }
```

### 输出

```
Display array using pointer syntax, operator*
Element 0 = 24
Element 1 = -1
Element 2 = 365
Element 3 = -999
Element 4 = 2011
Display array using ptr with array syntax, operator[]
Element 0 = 24
Element 1 = -1
Element 2 = 365
Element 3 = -999
Element 4 = 2011
```

### 分析

该应用程序包含一个在第 8 行初始化为五个初始值的五个整数的静态数组。该应用程序使用两种替代方法显示此数组的内容——一种是在第 15 行使用数组变量 myNumbers 与间接运算符 (*)，另一种是在第 19 行使用指针变量与数组运算符 ([])。

因此，这个程序演示了数组 myNumbers 和指针 pointToNums 都表现出指针行为。换句话说，数组声明类似于在固定内存范围内操作的指针。请注意，你可以像在第 11 行那样将数组赋值给指针，但不能将指针赋值给数组。这是因为，就其本质而言，像 myNumbers 这样的数组是静态的，不能用作左值；myNumbers 不能被修改。

> **注意**
> 重要的是要记住，使用运算符 new 动态分配的指针仍然需要使用运算符 delete 来释放，即使你使用通常与静态数组一起使用的语法访问了数据。
> 如果你忘记这一点，你的应用程序会泄漏内存，这很不好。

## 使用指针时的常见编程错误

C++ 允许你动态分配内存，以便你可以优化和控制应用程序的内存消耗。与使用运行时环境（例如 C# 和 Java）的语言不同，C++ 不具备在不再需要内存资源时自动释放它们的垃圾回收器。使用指针管理内存资源的这种惊人控制力，伴随着大量犯错的机会。

### 内存泄漏

这可能是编程不佳的 C++ 应用程序中最常见的问题之一：运行时间越长，消耗的内存越多，系统变得越慢。内存泄漏通常发生在程序员未确保应用程序在内存块不再需要后，使用与 `new` 匹配的 `delete` 调用来释放动态分配的内存时。

由你——程序员——来确保所有分配的内存也由应用程序释放。绝不应该允许发生这样的事情：

```
int* pointToNums = new int[5]; // initial allocation
// use pointToNums
...
// forget to release using delete[] pointToNums;
...
// make another allocation and overwrite
pointToNums = new int[10]; // leaks the previously allocated memory
```

### 指向无效内存位置的指针

当你使用运算符 * 解引用指针以访问所指向的值时，你需要确保指针包含有效的内存位置，否则你的程序将要么崩溃，要么表现异常。虽然这听起来合乎逻辑，但无效指针是应用程序崩溃的相当常见的原因。指针可能因多种原因而无效，主要归因于糟糕的编程和内存管理。指针可能无效的典型情况在清单 8.13 中所示。

### 输入

### 清单 8.13 在使用指针存储布尔值的程序中存在不良的指针卫生习惯

```
0: #include <iostream>
1: using namespace std;
2:
3: int main()
4: {
5:     // uninitialized pointer (bad)
6:     bool* isSunny;
7:
8:     cout << "Is it sunny (y/n)? ";
9:     char userInput = 'y';
10:    cin >> userInput;
11:
```
