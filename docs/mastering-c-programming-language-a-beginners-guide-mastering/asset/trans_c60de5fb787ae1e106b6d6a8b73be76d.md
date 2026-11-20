

| 序号 | 函数及用途 |
|---|---|
| 7 | `double sqrt(double);` 该函数接受一个整数并返回其平方根。 |
| 8 | `int abs(int);` 返回传递给此方法的整数的绝对值。 |
| 9 | `double fabs(double);` 返回传递给此方法的任何小数的绝对值。 |
| 10 | `double floor(double);` 查找小于或等于输入的最大整数。 |

### 示例:

```
#include <iostream>
#include <cmath>
using namespace std;

int main () {
  // number definition:
  short s = 10;
  long l = 100000;
  float f = 20.47;

  // mathematical operations;
  cout << "sin(d) : " << sin(d) << endl;
  cout << "abs(i) : " << abs(i) << endl;

  return 0;
}
```

## 数组

在 C++ 中，数组是一种数据结构，用于以固定大小的顺序存储相同类型的对象的固定大小顺序集合。虽然数组用于存储数据，但通常将其视为相同类型变量的集合更为方便。

与其定义 number0、number1... 和 number49 等单独变量，不如声明一个名为 numbers 的单一数组变量，并使用 numbers[0]、numbers[1]、...、numbers[49] 来表示单个变量。

### 语法:

```
type arrayName [ arraySize ];
```

| 序号 | 描述 |
|---|---|
| 1 | 多维数组 C++ 支持多维数组。二维数组是多维数组中最基本的类型。 |
| 2 | 数组指针 仅提供数组名而不带任何索引将创建对数组第一个成员的引用。 |
| 3 | 将数组传递给函数 通过提供不带索引的数组名，可以向方法发送一个引用。 |
| 4 | 从函数返回数组 C++ 中的函数可以返回一个数组。 |

## 字符串

字符串有两种不同的表示形式。

- 1. 字符字符串是 C 风格的。
- 2. 标准 C++ 引入了 string 类类型。

### 字符字符串

字符字符串是在 C 编程语言中构思的，并且在 C++ 中仍然受支持。这个字符串是一个字符的一维数组，末尾带有空字符 '\0'。另一方面，以空结尾的字符串包括构成字符串的字符，后跟空字符。

```
char a[5] = {'H', 'e', 'l', 'l', 'o'};
```

### 示例:

```
#include <iostream>
using namespace std;
int main () {
 char a[5] = {'H', 'e', 'l', 'l', 'o'};
 cout << "Message: ";
 cout << a << endl;
 return 0;
}
```

### 输出:

Message: Hello

### 以空结尾的字符串操作函数包括:

| 序号 | 函数 |
|---|---|
| 1 | strcpy(s1, s2); 将字符串 s2 复制到字符串 s1 中。 |
| 2 | strcat(s1, s2); 将字符串 s2 追加到字符串 s1 的末尾。 |
| 3 | strlen(s1); 返回字符串 s1 的长度。 |
| 4 | strcmp(s1, s2); 如果 s1 和 s2 相等，则返回 0；如果 s1<s2，则返回小于 0 的值；如果 s1>s2，则返回大于 0 的值。 |
| 5 | strchr(s1, ch); 返回字符 ch 在字符串 s1 中首次出现的位置的指针。 |
| 6 | strstr(s1, s2); 返回字符串 s2 在字符串 s1 中首次出现的位置的指针。 |

### 字符串类

库包含一个 string 类类型，支持上述所有操作以及更多功能。

### 示例:

```
#include <iostream>
#include <string>

using namespace std;

int main () {

string str1 = "Hello";
string str2;
int len;

// copy str1 into str2
str2 = str1;
cout << "str2 : " << str2 << endl;
return 0;
}
```

### 输出:

str2: Hello

## 指针

C++ 指针易于理解和使用，虽然有些 C++ 任务使用指针会更简单，但其他任务（例如动态内存分配）离不开指针。

指针是一个值为另一个变量位置的变量。在使用指针之前，就像任何其他变量或常量一样，应对其进行声明。

### 语法:

```
type *var-name;
```

用于声明指针的星号同样也是用于乘法的星号。

```
float *fp; // pointer to a float
char *ch // pointer to character
```

| 序号 | 描述 |
| :--- | :--- |
| 1 | 空指针<br>C++ 支持空指针，即在各种标准库中定义的值为零的常量。 |
| 2 | 指针算术<br>可以在指针上使用算术运算符 ++、--、+ 和 -。 |
| 3 | 指针与数组<br>指针和数组有着非常密切的关系。 |
| 4 | 指针数组<br>数组可用于存储多个指针。 |
| 5 | 指针的指针<br>在 C++ 中，可以有指向指针的指针，以此类推。 |
| 6 | 将指针传递给函数<br>通过引用或地址传递参数，允许被调用的函数修改调用代码中提供的参数。 |
| 7 | 从函数返回指针<br>C++ 中的函数可以返回指向局部变量、静态变量或动态分配内存的指针。 |

## 日期和时间

C++ 标准库缺乏合适的数据类型，因此从 C 继承了处理日期和时间的结构和方法。要在 C++ 应用程序中访问与日期和时间相关的函数和结构，必须包含 <ctime> 头文件。

与时间相关的四种类型是 clock_t、time_t、size_t 和 tm。要将系统时间和日期表示为整数，请使用 clock_t、size_t 和 time_t 类型。

### 示例:

```
struct tm {
   int tm_sec;
   int tm_min;
   int tm_hour;
   int tm_mday;
   int tm_mon;
   int tm_year;
   int tm_wday;
   int tm_yday;
};
```

| 序号 | 函数 |
| :--- | :--- |
| 1 | time_t time(time_t *time);<br>以自 1970 年 1 月 1 日以来的秒数返回系统当前日历时间。如果系统没有时间，则返回值 1。 |
| 2 | char *ctime(const time_t *time);<br>此函数生成形式为 day month year hours:minutes:seconds year\n\0 的字符串。 |
| 3 | `struct tm *localtime(const time_t *time);`<br>这将为您提供一个指向 tm 结构的指针，用于指示本地时间。 |
| 4 | `clock_t clock(void);`<br>这大致估计了调用应用程序运行了多长时间。如果时间不可用，则返回值 -1。 |
| 5 | `char * asctime ( const struct tm * time );`<br>这将返回对字符串的引用，该字符串包含 time 所指向结构中的数据，并已转换为形式：date (day, month) seconds: minutes: hours: minutes: seconds: minutes: minutes: year\n\0。 |
| 6 | `struct tm *gmtime(const time_t *time);`<br>这将返回一个带有时间引用的 tm 结构。协调世界时 (UTC)（基本上是格林威治标准时间）用于指示时间 (GMT)。 |
| 7 | `time_t mktime(struct tm *time);`<br>返回由 time 引用的结构中的时间的日历时间等效值。 |
| 8 | `double difftime ( time_t time2, time_t time1 );`<br>此函数计算 time1 和 time2 之间的秒数差。 |
| 9 | `size_t strftime();`<br>此函数允许您以指定方式格式化日期和时间。 |

## 基本输入/输出

输入/输出发生在流中，流是逐字节的序列。从控制台、磁盘驱动器或网络连接等设备到主内存的字节进展称为输入，而从主内存到显示屏、打印机、磁盘驱动器或网络连接等设备的字节进展称为输出。

| 序号 | 头文件及功能 |
| :--- | :--- |
| 1 | **<iostream>**<br>此文件定义了 cin、cout、cerr 和 clog 对象，它们分别对应标准输入流、标准输出流、无缓冲标准错误流和缓冲标准错误流。 |
| 2 | **<iomanip>**<br>此文件声明了 setw 和 setprecision 等服务，有助于使用所谓的参数化流操纵符进行格式化 I/O。 |
| 3 | **<fstream>**<br>此文件定义了用户控制的文件处理服务。 |

## 数据结构

数据结构是任何编程项目中巨大且不可避免的元素。细胞作为生命的最小单位，同样依赖于人类进行各种生物过程。被称为“数据”的编程基本单元支撑着整个 C++ 程序。数据结构的实现使我们能够以有意义的方式进行数据表示、存储、组织等数据操作。

信息类型只是具有相似名称的可比信息的集合。可比信息类型具有可比属性并表现可比，例如占用相似的计算机内存并发挥相似的功能。

信息有两种主要类型:

- 1. 原始数据类型：这些信息类型也称为原始数据类型。这些是预定义的信息类型，可提供

