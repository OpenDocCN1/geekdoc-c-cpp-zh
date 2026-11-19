

```cpp
int count = 5;
short status = 2;
char letter = 'A';
string s = "ABC";

int* pCount = &count;
short* pStatus = &status;
char* pLetter = &letter;
string* pString = &s;

pCount = &count;
```

&：取地址运算符  
&count 表示 count 的地址

*：间接运算符（解引用运算符）  
*pCount 表示将 pCount 所指向的值赋给 v。

![](img/ee1edca5e149dc7b6a059a942086b278_437_0.png)

图 11.1 pCount 包含变量 count 的内存地址。

清单 11.1 提供了一个完整示例，演示指针的用法。

```cpp
LISTING 11.1 TestPointer.cpp

1 #include <iostream>
2 using namespace std;
3
4 int main()
5 {
6   int count = 5;
7   int* pCount = &count;
```

- 访问 count 第 8 行
- 访问 &count 第 9 行
- 访问 pCount 第 11 行
- 访问 *pCount 第 12 行

```cpp
8 cout << "The value of count is " << count << endl;
9 cout << "The address of count is " << &count << endl;
10 cout << "The address of count is " << pCount << endl;
11 cout << "The value of count is " << *pCount << endl;
12
13
14 return 0;
15 }
```

![](img/ee1edca5e149dc7b6a059a942086b278_438_0.png)

第 6 行声明一个名为 count、初始值为 5 的变量。第 7 行声明一个名为 pCount 的指针变量，并用变量 count 的地址对其进行初始化。图 11.1 显示了 count 和 pCount 之间的关系。

指针可以在声明时初始化，也可以通过赋值语句初始化。但是，如果将地址赋给指针，语法如下：

```cpp
pCount = &count; // Correct
```

而不是

```cpp
*pCount = &count; // Wrong
```

第 10 行使用 &count 显示 count 的地址。第 11 行显示 pCount 中存储的值，该值与 &count 相同。count 中存储的值在第 9 行直接从 count 检索，在第 12 行通过指针变量使用 *pCount 间接检索。

### 间接引用

通过指针变量使用 *pointer 引用值通常称为间接寻址。从指针引用值的语法如下：

```cpp
*pointer
```

例如，可以使用以下方式增加 count：

```cpp
count++; // Direct reference
```

或

```cpp
(*pCount)++; // Indirect reference
```

间接运算符 解引用运算符 已解引用

前面语句中使用的星号 (*) 称为间接运算符或解引用运算符（dereference 意为间接引用）。当对指针进行解引用时，将检索指针中存储的地址处的值。你可以将 *pCount 读作“由 pCount 间接指向的值”，或简称为“由 pCount 指向的值”。

关于指针的以下几点值得注意：

- 星号 (*) 在 C++ 中可用于三种不同的方式：
  - 作为乘法运算符，例如
    ```cpp
    double area = radius * radius * 3.14159;
    ```
  - 声明指针变量，例如
    ```cpp
    int* pCount = &count;
    ```
  - 作为解引用运算符，例如
    ```cpp
    (*pCount)++;
    ```

不用担心。编译器可以判断程序中符号 * 的用途。

指针变量的声明带有类型，如 int 或 double。必须为同类型变量的地址进行赋值。如果变量的类型与指针的类型不匹配，则是语法错误。例如，以下代码是错误的：

```cpp
int area = 1;
double *pArea = &area; // Wrong
```

可以将指针赋给同类型的另一个指针，但不能将指针赋给非指针变量。例如，以下代码是错误的：

```cpp
int area = 1;
int *pArea = &area;
int i = pArea; // Wrong
```

指针是变量。因此，变量的命名约定也适用于指针。到目前为止，我们为指针命名时使用前缀 p，例如 pCount 和 pArea。但是，无法强制执行此约定。很快你就会意识到，数组名实际上就是一个指针。

与局部变量一样，如果不初始化局部指针，则会分配一个任意值。指针可以初始化为 0，这是一个特殊值，用于指示指针不指向任何内容。为防止错误，应始终初始化指针。对未初始化的指针进行解引用可能导致严重的运行时错误，或意外修改重要数据。许多 C++ 库（包括 <cstdlib>）将 NULL 定义为值为 0 的常量。使用 NULL 比使用 0 更具描述性。

假设 pX 和 pY 是变量 x 和 y 的两个指针变量，如图 11.2 所示。为了理解变量及其指针之间的关系，让我们来看看将 pY 赋给 pX 以及将 *pY 赋给 *pX 的效果。

语句 pX = pY 将 pY 的内容赋给 pX。pY 的内容是变量 y 的地址。因此，此赋值后，pX 和 pY 包含相同的内容，如图 11.2a 所示。

现在考虑 *pX = *pY。在 pX 和 pY 前面带有星号符号时，你处理的是由 pX 和 pY 指向的变量。*pX 指的是 x 中的内容，*pY 指的是 y 中的内容。因此，语句 *pX = *pY 将 6 赋给 *pX，如图 11.2b 所示。

可以使用以下语法声明 int 指针：

```cpp
int * p;
```

或

```cpp
int *p;
```

或

```cpp
int * p;
```

这些都等效。哪个更好是个人偏好的问题。本书使用 int * p 样式声明指针，原因有二：

- 1. int * p 明确将类型 int* 与标识符 p 分开。p 的类型是 int*，而不是 int。

![](img/ee1edca5e149dc7b6a059a942086b278_440_0.png)

图 11.2 (a) 将 pY 赋给 pX；(b) 将 *pY 赋给 *pX。

- 2. 书中后面你会看到，函数可能返回指针。将函数标题写为

```cpp
typeName* functionName(parameterList);
```

比写为

```cpp
typeName *functionName(parameterList);
```

更直观。

使用 int* p 样式语法的一个缺点是，可能会导致如下错误：

```cpp
int* p1, p2;
```

这一行看起来像是声明了两个指针，但实际上与以下内容相同：

```cpp
int *p1, p2;
```

我们建议始终像下面这样在单独一行上声明指针变量：

```cpp
int* p1;
```

```cpp
int* p2;
```

### 11.1 如何声明指针变量？局部指针变量有默认值吗？

### 11.2 如何将变量的地址赋给指针变量？以下代码有什么问题？

```cpp
int x = 30;
int* pX = x;
cout << "*x is " << x << endl;
cout << "x is " << pX << endl;
```

### 11.3 显示以下代码的输出：

```cpp
int x = 30;
int* p = &x;
cout << *p << endl;
int y = 40;
p = &y;
cout << *p << endl;
```

### 11.4 显示以下代码的输出：

```cpp
double x = 3.5;
double* p1 = &x;
double y = 4.5;
double* p2 = &y;
cout << *p1 + *p2 << endl;
```

### 11.5 显示以下代码的输出：

```cpp
string s = "ABCD";
string* p = &s;
cout << p << endl;
cout << *p << endl;
cout << (*p)[0] << endl;
```

### 11.6 以下代码有什么问题？

```cpp
double x = 3.0;
int* pX = &x;
```

### 11.7 如果 p1 和 p2 定义如下，p1 和 p2 都是指针变量吗？

```cpp
double* p1, p2;
```

## 11.3 使用 typedef 关键字定义同义类型

可以使用 typedef 关键字定义同义词。

回顾一下，unsigned 类型等同于 unsigned int。C++ 允许你使用 typedef 关键字定义自定义同义类型。同义类型可用于简化编码并避免潜在错误。

为现有数据类型定义新同义词的语法如下：

```cpp
typedef existingType newType;
```

例如，以下语句将 integer 定义为 int 的同义词：

```cpp
typedef int integer;
```

因此，现在可以使用以下方式声明 int 变量：

```cpp
integer value = 40;
```

typedef 声明不会创建新数据类型。它仅为数据类型创建一个同义词。此功能用于定义指针类型名，以使程序易于阅读。例如，可以按如下方式为 int* 定义名为 intPointer 的类型：

```cpp
typedef int* intPointer;
```

现在可以按如下方式声明整型指针变量：

```cpp
intPointer p;
```

这与以下内容相同：

```cpp
int* p;
```

使用指针类型名的一个优点是避免涉及缺少星号的错误。如果打算声明两个指针变量，以下声明是错误的：

```cpp
int* p1, p2;
```

避免此错误的好方法是使用同义类型 intPointer，如下所示：

```cpp
intPointer p1, p2;
```

使用此语法，p1 和 p2 均声明为 intPointer 类型的变量。

### 11.8 如何定义名为 doublePointer、与 double* 同义的新类型？

## 11.4 将 const 与指针一起使用

常量指针指向常量内存位置，但内存位置中的实际值可以更改。

你已学习如何使用 const 关键字声明常量。声明后，常量不能更改。可以声明常量指针。例如：

```cpp
double radius = 5;
double* const p = &radius;
```

这里 p 是常量指针。它必须在同一语句中声明和初始化。以后不能为 p 分配新地址。虽然 p 是常量，但 p 指向的数据不是常量。可以更改它。例如，以下语句将 radius 更改为 10：

```cpp
*p = 10;
```

能否声明被解引用的数据为常量？可以。可以在数据类型前添加 const 关键字，如下所示：

![](img/ee1edca5e149dc7b6a059a942086b278_442_0.png)

在这种情况下，指针是常量，指针指向的数据也是常量。

