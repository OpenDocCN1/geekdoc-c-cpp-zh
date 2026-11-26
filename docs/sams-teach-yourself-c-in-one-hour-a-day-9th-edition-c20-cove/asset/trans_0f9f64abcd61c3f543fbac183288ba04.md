

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_58_0.png)

图 3.2 16位有符号短整数中位的组织。

因此，存储16位的有符号数可包含从–32,768到32,767的值，而存储8位的数可包含从–128到127的值。如果你再次查看表3.1，请注意，(signed) short是支持16位空间中正负整数值的类型。

## 有符号整数类型 short、int、long 和 long long

整数类型 short、int、long 和 long long 在大小和可容纳的值范围上有所不同。int 可能是最常用的类型，在大多数编译器中宽度为 32 位。根据特定变量预期持有的最大值，使用正确的类型非常重要。

声明有符号类型的变量很简单：

```
short int gradesInMath = -5; // not your best score
int moneyInBank = -70000; // overdraft
long populationChange = -85000; // reducing population
long long countryGDP_YoY = -70000000000; // GDP lower by 70 billion
```

### 无符号整数类型 unsigned short、unsigned int、unsigned long 和 unsigned long long

与它们的有符号对应类型不同，无符号整数变量类型没有牺牲一位来存储符号信息，因此支持两倍的正值。

声明无符号类型的变量同样简单：

```
unsigned short int numColorsInRainbow = 7;
unsigned int numEggsInBasket = 24; // will always be positive
unsigned long numCarsInNewYork = 7000000;
unsigned long long countryMedicareExpense = 70000000000;
```

> **注意**
> 当你预期只有正值时，使用无符号变量类型。因此，如果你在统计收获的苹果数量，请不要使用 int；请使用 unsigned int。后者在正范围内可容纳的值是前者的两倍。

> **注意**
> 无符号类型可能并非在所有情况下都适用。例如，银行应用程序需要存储负账户余额以支持透支功能。在这种情况下，你不会使用无符号类型。

### 通过选择正确的数据类型避免溢出错误

short、int、long、unsigned short、unsigned int、unsigned long 等数据类型对数字的容纳能力是有限的。当你在算术运算中超过所选类型施加的限制时，就会发生溢出。

以 unsigned short 为例。short 数据类型占用 16 位，因此可容纳 0 到 65,535 的值。当你在 unsigned short 中给 65,535 加 1 时，值会溢出到 0。这就像汽车的里程表，当它只能支持五位数且汽车行驶了 99,999 公里（或英里）时，会发生机械溢出。

在这种情况下，unsigned short 从来都不是这种计数器的正确类型。程序员本应使用 unsigned int 来支持高于 65,535 的数字。

对于范围为 –32,768 到 32,767 的有符号 short 整数，给 32,767 加 1 可能会导致有符号整数取得最高负值。此行为取决于编译器。

清单 3.4 演示了你可能通过算术运算无意中引入的溢出错误。

### 输入

### 清单 3.4 有符号和无符号整数溢出错误的不良影响示例

```
1: #include <iostream>
2: using namespace std;
3:
4: int main()
5: {
6:     unsigned short uShortValue = 65535;
7:     cout << "unsigned short 65535 + 1 = ";
8:     cout << ++uShortValue << endl;
9:
10:     short signedShort = 32767;
11:     cout << "signed short 32767 + 1 = ";
12:     cout << ++signedShort << endl;
13:
14:     return 0;
15: }
```

### 输出

unsigned short 65535 + 1 = 0
signed short 32767 + 1 = -32768

### 分析

输出表明，非意外溢出情况会导致应用程序出现不可预测且不符合直觉的行为。第 8 行和第 12 行分别对先前初始化为其最大支持值（即 65,535 和 32,767）的 unsigned short 和 signed short 进行递增。输出展示了递增操作后整数持有的值——即 unsigned short 中 65,535 溢出为 0，signed short 中 32,767 溢出为 –32,768。你不会期望递增操作的结果会减少所涉及的值，但当整数类型溢出时，情况正是如此。如果你使用所涉及的值来分配内存，那么使用 unsigned short 时，你可能会遇到这种情况：实际需要 65,536 字节，却只请求了 0 字节。

### 注意

> 清单 3.4 中第 8 行和第 12 行看到的递增操作 ++uShortValue 和 ++signedShort 使用前置递增运算符。运算符将在第 5 课中详细说明。

## 浮点类型 float 和 double

浮点类型用于存储实数——即可以是正数或负数且可以包含小数值的数字。因此，如果你想在 C++ 变量中存储圆周率 pi（22 / 7，或 3.14）的值，请使用浮点类型。

声明这些类型的变量遵循与清单 3.1 中 int 完全相同的模式。因此，允许你存储小数值的 float 将声明为

```
float pi = 3.14;
```

而双精度浮点数（简称为 double）定义为

```
double morePrecisePi = 22.0 / 7;
```

> **提示**
> 
> 你可以使用单引号形式的分组分隔符。这可以提高可读性，如以下初始化所示：

```
int moneyInBank = -70'000; // -70000
long populationChange = -85'000; // -85000
// -70 billion:
long countryGDPChange = -70'000'000'000'000;
double pi = 3.141'592'653'59; // 3.14159265359
```

> **注意**
> 
> 迄今提到的数据类型通常被称为 POD（普通旧数据）。

## 使用 **sizeof()** 确定变量的大小

大小是编译器在程序员声明变量以保存分配给它的数据时所保留的内存量。变量的大小取决于其类型，C++ 有一个非常方便的运算符，称为 **sizeof()**，它告诉你变量或类型的大小（以字节为单位）。

> **提示**
> 
> 你不可避免地会遇到 **size_t**，它表示一个无符号整数。它也是 **sizeof()** 的返回类型，用于以字节为单位给出变量的大小。

使用 sizeof() 很简单。要确定整数的大小，请使用参数 int（类型）调用 sizeof()，如下所示，并在清单 3.5 中进一步演示：

```
cout << "Size of an int: " << sizeof(int);
```

### 输入

### 清单 3.5 查找标准 C++ 变量类型的大小

```
1: #include <iostream>
2:
3: int main()
4: {
5:     using namespace std;
6:     cout << "Computing the size of inbuilt variable types" << endl;
7:
8:     cout << "sizeof bool: " << sizeof(bool) << endl;
9:     cout << "sizeof char: " << sizeof(char) << endl;
10:    cout << "sizeof unsigned short int: " << sizeof(unsigned short) << endl;
11:    cout << "sizeof short int: " << sizeof(short) << endl;
12:    cout << "sizeof unsigned long int: " << sizeof(unsigned long) << endl;
13:    cout << "sizeof long: " << sizeof(long) << endl;
14:    cout << "sizeof int: " << sizeof(int) << endl;
15:    cout << "sizeof uns. long long: " << sizeof(unsigned long long) << endl;
16:    cout << "sizeof long long: " << sizeof(long long) << endl;
17:    cout << "sizeof unsigned int: " << sizeof(unsigned int) << endl;
18:    cout << "sizeof float: " << sizeof(float) << endl;
19:    cout << "sizeof double: " << sizeof(double) << endl;
20:
21:    cout << "The output changes with compiler, hardware and OS" << endl;
22:
23:    return 0;
24: }
```

![](img/bfe1e10d2bf69f8a8d1489d0304183e2_62_0.png)

### 输出

```
Computing the size of inbuilt variable types
sizeof bool: 1
sizeof char: 1
sizeof unsigned short int: 2
sizeof short int: 2
sizeof unsigned long int: 4
sizeof long: 4
sizeof int: 4
sizeof uns. long long: 8
```

