

15. 以下代码片段的输出是什么？假设代码嵌入在一个正确且完整的程序中。

```
int array_size = 10;
int *a;
a = new int[array_size];
int i;
for (i = 0; i < array_size; i++)
    a[i] = i;
while (*a < 9)
{
    a++;
    cout << *a << " ";
}
cout << endl;
```

## 多维动态数组（可选）

你可以拥有多维动态数组。你只需要记住，多维数组是数组的数组，或者是数组的数组的数组，以此类推。例如，要创建一个二维动态数组，你必须记住它是一个数组的数组。要创建一个整数的二维数组，你首先创建一个类型为 int* 的一维指针动态数组，这是一维 int 数组的类型。然后，你为指针数组中的每个索引变量创建一个 int 的动态数组。

类型定义可能有助于理清思路。以下是普通一维 int 动态数组的变量类型：

```
typedef int* IntArrayPtr;
```

要获得一个 3-by-4 的 int 数组，你需要一个基类型为 IntArrayPtr 的数组。例如：

```
IntArrayPtr *m = new IntArrayPtr[3];
```

这是一个包含三个指针的数组，每个指针都可以指向一个 int 的动态数组，如下所示：

```
for (int i = 0; i < 3; i++)
    m[i] = new int[4];
```

得到的数组 m 是一个 3-by-4 的动态数组。一个用于说明这一点的简单程序在显示 9.7 中给出。

务必注意显示 9.7 中 delete 的使用。由于动态数组 m 是一个数组的数组，for 循环中用 new 创建的每个数组都必须通过调用 delete[] 归还给自由存储管理器；然后，数组 m 本身必须通过另一次调用 delete[] 归还给自由存储。每创建一个数组的 new 调用都必须对应一次 delete[] 调用。（由于程序在 delete[] 调用后立即结束，我们可以安全地省略这些调用，但我们想说明它们的用法。）

## 显示 9.7 二维动态数组（第 1 部分，共 2 部分）

```
1 #include <iostream>
2 using namespace std;
3
4 typedef int* IntArrayPtr;
5
6 int main( )
7 {
8     int d1, d2;
9     cout << "Enter the row and column dimensions of the array:\n";
10    cin >> d1 >> d2;
11
12    IntArrayPtr *m = new IntArrayPtr[d1];
13    int i, j;
14    for (i = 0; i < d1; i++)
15        m[i] = new int[d2];
16    //m is now a d1 by d2 array.
17
18    cout << "Enter " << d1 << " rows of "
19        << d2 << " integers each:\n";
20    for (i = 0; i < d1; i++)
21        for (j = 0; j < d2; j++)
22            cin >> m[i][j];
23
24    cout << "Echoing the two-dimensional array:\n";
25    for (i = 0; i < d1; i++)
26    {
27        for (j = 0; j < d2; j++)
28            cout << m[i][j] << " ";
29        cout << endl;
30    }
31    for (i = 0; i < d1; i++)
32        delete[] m[i];
33    delete[] m;
34
35    return 0;
36 }
```

请注意，每创建一个数组的 new 调用都必须对应一次 delete[] 调用。（由于程序即将结束，这些 delete[] 调用其实并非真正需要，但在其他上下文中，包含它们可能很重要。）

## 显示 9.7 二维动态数组（第 2 部分，共 2 部分）

### 示例对话

```
Enter the row and column dimensions of the array:
3 4
Enter 3 rows of 4 integers each:
1 2 3 4
5 6 7 8
9 0 1 2
Echoing the two-dimensional array:
1 2 3 4
5 6 7 8
9 0 1 2
```

## 章节摘要

- 指针是一个内存地址，因此指针提供了一种通过命名计算机内存中变量的地址来间接命名变量的方式。

- 动态变量是在程序运行时创建（和销毁）的变量。

- 动态变量的内存位于计算机内存的一个特殊部分，称为自由存储。当程序使用完动态变量后，动态变量占用的内存可以归还给自由存储以供重复使用；这是通过 delete 语句完成的。

- 动态数组是其大小在程序运行时确定的数组。动态数组被实现为数组类型的动态变量。

## 自测练习答案

- 1. 指针是变量的内存地址。

- 2. 对于不谨慎的人或初学者来说，这看起来像是两个指向 int 类型的对象，即 int*。不幸的是，* 绑定到标识符，而不是绑定到类型（即不是绑定到 int）。结果是，此声明将 int_ptr1 声明为 int 指针，而 int_ptr2 只是一个普通的 int 变量。

```
int *p; //This declares a pointer variable that can
//hold a pointer to an int variable.
*p = 17; //Here, * is the dereference operator.
//This assigns 17 to the memory location pointed to by p.
```

| 10 | 20 |
|----|----|
| 20 | 20 |
| 30 | 30 |

如果将 *p1 = 30; 替换为 *p2 = 30;，输出将相同。

| 10 | 20 |
|----|----|
| 20 | 20 |
| 30 | 30 |

```
delete p;
```

```
typedef int* NumberPtr;
NumberPtr my_point;
```

new 运算符以类型作为其参数。new 在自由存储上为参数类型的变量分配适当大小的空间。它返回指向该内存的指针（即指向该新动态值的指针），前提是自由存储中有足够的可用内存。如果自由存储中没有足够的可用内存，你的程序将结束。

```
typedef char* CharArray;
```

```
cout << "Enter 10 integers:\n";
for (int i = 0; i < 10; i++)
cin >> entry[i];
```

```
delete [] entry;
```

- 0 1 2 3 4 5 6 7 8 9

- 0 1 2 3 4 5 6 7 8 9

- 0 1 2 3 4 5 6 7 8 9

- 1 2 3 4 5 6 7 8 9

## 实践程序

实践程序通常可以通过一个直接应用本章介绍的编程原则的短程序来解决。

在 C 编程语言中，没有按引用传递语法来按引用向函数传递变量。相反，变量是通过指针传递的（为了令人困惑，有时按指针传递被称为按引用传递）。这个实践程序要求你做与 C 相同的事情，在实际中使用 C++ 的引用参数语法实现会更简单。以下是一个以整数指针作为输入的函数的头部：

```
void addOne(int *ptrNum);
```

完成该函数，使其给 ptrNum 引用的整数加 1。编写一个 main 函数，定义一个整数变量，赋予初始值，调用 addOne，并输出该变量。它应该增加 1。

- 2. 编写一个程序，提示用户输入一个名为 numDoubles 的整数。创建一个可以存储 numDoubles 个 double 的动态数组，并创建一个循环，允许用户将 double 输入到数组的每个条目中。遍历数组，计算平均值并输出。在退出前删除分配给动态数组的内存。

- 3. 这个实践程序要求你阅读关于指针运算的可选部分。完成函数 isPalindrome，使其在字符串 cstr 是回文（正反拼写相同）时返回 true，否则返回 false。该函数使用 cstring 库。

```
bool isPalindrome(char* cstr)
{
    char* front = cstr;
    char* back = cstr + strlen(cstr)-1;
    while (front < back)
    {
        // Complete code here
    }
    return true;
}
```

以下是一个用于快速测试的示例 main 函数：

```
int main()
{
    char s1[50] = "neveroddoreven";
    char s2[50] = "not a palindrome";
    cout << isPalindrome(s1) << endl; // true
    cout << isPalindrome(s2) << endl; // false
    return 0;
}
```

## 编程项目

编程项目比实践程序需要更多的问题解决能力，通常可以用多种不同的方式解决。访问 www.myprogramminglab.com 在线完成许多这些编程项目并获得即时反馈。

- 1. 使用动态数组完成第 7 章中的编程项目 7。在这个问题的版本中，使用动态数组存储每个大数中的每一位数字。

