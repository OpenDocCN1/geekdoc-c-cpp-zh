

```cpp
// Fig. 7.5: fig07_05.cpp
// Set array s to the even integers from 2 to 10.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
   // const variable can be used to specify array size
   const size_t arraySize = 5; // must initialize in declaration
   array< int, arraySize > s; // array s has 5 elements

   for ( size_t i = 0; i < s.size(); ++i ) // set the values
      s[ i ] = 2 + 2 * i;

   cout << "Element" << setw( 13 ) << "Value" << endl;

   // output contents of array s in tabular format
   for ( size_t j = 0; j < s.size(); ++j )
      cout << setw( 7 ) << j << setw( 13 ) << s[ j ] << endl;
} // end main
```

| 元素 | 值 |
| :--- | :--- |
| 0 | 2 |
| 1 | 4 |
| 2 | 6 |
| 3 | 8 |
| 4 | 10 |

图 7.5 | 将数组 s 设置为从 2 到 10 的偶数。

在声明时的表达式，之后不可修改（如图 7.6 和图 7.7 所示）。常量变量也称为命名常量或只读变量。

**常见编程错误 7.2**
在声明时未初始化常量变量是编译错误。

**常见编程错误 7.3**
在可执行语句中给常量变量赋值是编译错误。

```cpp
// Fig. 7.6: fig07_06.cpp
// Using a properly initialized constant variable.
#include <iostream>
using namespace std;

int main()
{
```

图 7.6 | 使用正确初始化的常量变量。（第 1 部分，共 2 部分）

```cpp
const int x = 7; // initialized constant variable
cout << "The value of constant variable x is: " << x << endl;
// end main
```

常量变量 x 的值是：7

图 7.6 | 使用正确初始化的常量变量。（第 2 部分，共 2 部分）

```cpp
// Fig. 7.7: fig07_07.cpp
// A const variable must be initialized.
int main()
{
   const int x; // Error: x must be initialized
   x = 7; // Error: cannot modify a const variable
} // end main
```

Microsoft Visual C++ 编译器错误消息：

> error C2734: 'x' : const object must be initialized if not extern
> error C3892: 'x' : you cannot assign to a variable that is const

GNU C++ 编译器错误消息：

> fig07_07.cpp:6:14: error: uninitialized const 'x' [-fpermissive]
> fig07_07.cpp:8:8: error: assignment of read-only variable 'x'

LLVM 编译器错误消息：

> Default initialization of an object of const type 'const int'

图 7.7 | const 变量必须初始化。

在图 7.7 中，Microsoft Visual C++ 产生的编译错误将 int 变量 x 称为“常量对象”。C++ 标准将“对象”定义为任何“存储区域”。与类对象一样，基本类型变量也占用内存空间，因此常被称为“对象”。

常量变量可以放置在任何需要常量表达式的地方。在图 7.5 中，常量变量 arraySize 指定了第 13 行中数组 s 的大小。

> **良好编程实践 7.1** 将数组大小定义为常量变量而非字面常量，可以使程序更清晰。这种技术消除了所谓的“魔术数字”——未解释的数值。使用常量变量可以为字面常量提供名称，并有助于解释程序中该值的用途。

### 7.4.4 对数组元素求和

通常，数组的元素代表一系列用于计算的值。例如，如果数组的元素代表考试成绩，教授可能希望对数组元素求和，并使用该和来计算考试的班级平均分。

图 7.8 中的程序对四元素整数数组 a 中包含的值求和。该程序在第 10 行声明、创建并初始化数组。for 语句（第 14–15 行）执行计算。作为数组 a 初始值提供的值也可以从键盘上的用户或磁盘上的文件读入程序中（参见第 14 章，文件处理）。例如，for 语句

```cpp
for ( size_t j = 0; j < a.size(); ++j )
cin >> a[ j ];
```

每次从键盘读取一个值并将其存储在元素 a[j] 中。

```cpp
// Fig. 7.8: fig07_08.cpp
// Compute the sum of the elements of an array.
#include <iostream>
#include <array>
using namespace std;

int main()
{
   const size_t arraySize = 4; // specifies size of array
   array< int, arraySize > a = { 10, 20, 30, 40 };
   int total = 0;

   // sum contents of array a
   for ( size_t i = 0; i < a.size(); ++i )
   total += a[ i ];

   cout << "Total of array elements: " << total << endl;
} // end main
```

数组元素总计：100

图 7.8 | 计算数组元素之和。

### 7.4.5 使用条形图以图形方式显示数组数据

许多程序以图形方式向用户展示数据。例如，数值通常显示为条形图中的条形。在这样的图表中，较长的条形代表成比例的较大数值。以图形方式显示数值数据的一种简单方法是使用条形图，将每个数值显示为星号（*）组成的条形。

教授通常喜欢查看考试的成绩分布。教授可能会绘制各个类别中的成绩数量图表，以可视化成绩分布。假设成绩为 87、68、94、100、83、78、85、91、76 和 87。有一个 100 分，两个 90 分段，四个 80 分段，两个 70 分段，一个 60 分段，没有低于 60 分的成绩。我们的下一个程序（图 7.9）将这些数据存储在一个包含 11 个元素的数组中，每个元素对应一个成绩类别。例如，n[0] 表示 0–9 分段的成绩数量，n[7] 表示 70–79 分段的成绩数量，以及

```cpp
// Fig. 7.9: fig07_09.cpp
// Bar chart printing program.
#include <iostream>
#include <iomanip>
#include <array>
using namespace std;

int main()
{
   const size_t arraySize = 11;
   unsigned int n[ arraySize ] =
   { 0, 0, 0, 0, 0, 0, 1, 2, 4, 2, 1 };

   cout << "Grade distribution:" << endl;

   // for each element of array n, output a bar of the chart
   for ( size_t i = 0; i < n.size(); ++i )
   {
      // output bar labels ("0-9:", ..., "90-99:", "100: " )
      if ( 0 == i )
         cout << " 0-9: ";
      else if ( 10 == i )
         cout << " 100: ";
      else
         cout << i * 10 << "-" << ( i * 10 ) + 9 << ": ";

      // print bar of asterisks
      for ( unsigned int stars = 0; stars < n[ i ]; ++stars )
         cout << '*';

      cout << endl; // start a new line of output
   } // end outer for
} // end main
```

Grade distribution:
0-9:
10-19:
20-29:
30-39:
40-49:
50-59: *
60-69: *
70-79: **
80-89: ****
90-99: ***
100: *

图 7.9 | 条形图打印程序。

n[10] 表示 100 分的成绩数量。图 7.15–7.16 和图 7.22–7.23 中的 GradeBook 版本包含根据一组成绩计算这些成绩频率的代码。目前，我们通过查看这组成绩手动创建数组。

该程序从数组中读取数字，并以条形图的形式绘制信息，显示每个成绩范围，后跟表示该范围内成绩数量的星号条形。要为每个条形加标签，第 20–25 行根据计数器变量 i 的当前值输出一个成绩范围（例如，“70–79: ”）。嵌套 for 语句（第 28–29 行）输出条形。注意第 28 行中的循环继续条件（stars < n[i]）。每次程序到达内层 for 时，循环从 0 计数到 n[i]，从而使用数组 n 中的值来确定要显示的星号数量。在此示例中，n[0]–n[5] 包含零，因为没有学生获得低于 60 分的成绩。因此，程序在前六个成绩范围旁不显示星号。

### 7.4.6 将数组元素用作计数器

有时，程序使用计数器变量来汇总数据，例如调查结果。在图 6.9 中，我们在掷骰子程序中使用了单独的计数器，以跟踪程序掷骰子 6,000,000 次时每个面出现的次数。该程序的数组版本如图 7.10 所示。此版本还使用了在第 6.9 节中介绍的新 C++11 随机数生成功能。

图 7.10 使用数组 frequency（第 18 行）来计算骰子每个面出现的次数。该程序第 22 行的单个语句替换了图 6.9 中第 23–45 行的 switch 语句。第 22 行使用随机值来确定哪个 frequency 元素

![](img/0310f3cd20c160f0738f75124d000f05_323_0.png)

```cpp
// Fig. 7.10: fig07_10.cpp
// Die-rolling program using an array instead of switch.
#include <iostream>
#include <iomanip>
#include <array>
#include <random>
#include <ctime>
using namespace std;

int main()
{
   // use the default random-number generation engine to
   // produce uniformly distributed pseudorandom int values from 1 to 6
   default_random_engine engine( static_cast< unsigned int >( time( 0 ) ) );
   uniform_int_distribution< unsigned int > randomInt( 1, 6 );

   const size_t arraySize = 7; // ignore element zero
   array< unsigned int, arraySize > frequency = {}; // initialize to 0s

   // roll die 6,000,000 times; use die value as frequency index
   for ( unsigned int roll = 1; roll <= 6000000; ++roll )
      ++frequency[ randomInt( engine ) ];

   cout << "Face" << setw( 13 ) << "Frequency" << endl;

   // output each array element's value
   for ( size_t face = 1; face < frequency.size(); ++face )
      cout << setw( 4 ) << face << setw( 13 ) << frequency[ face ]
         << endl;

   } // end main
```

图 7.10 | 使用数组而非 switch 的掷骰子程序。（第 1 部分，共 2 部分）。

