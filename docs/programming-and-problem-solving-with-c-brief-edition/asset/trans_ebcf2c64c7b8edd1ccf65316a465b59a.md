

对数组进行聚合算术运算也不被允许：

```
one = one + two; // Not valid
```

可以比较数组，但结果可能不符合你的预期：

```
if (one == two) // Not what you expect
```

这条语句并非比较两个数组中存储的值，而是检查数组是否存储在内存的同一地址。同样，尝试将数组作为返回值函数的返回值，会返回数组第一个元素的内存地址：

```
return one; // Returns address of the first element of one
```

你能对整个数组做的唯一事情，就是将其作为参数传递给函数：

```
DoSomething(one);
```

将数组作为参数传递，会使函数能够访问整个数组。下表比较了数组和结构体在聚合操作方面的差异。

| 聚合操作 | 数组 | 结构体 |
|---|---|---|
| I/O | 否（C 字符串除外） | 否 |
| 赋值 | 否 | 是 |
| 算术 | 否 | 否 |
| 比较 | 否 | 否 |
| 参数传递 | 按引用 | 按值或按引用 |
| 作为函数返回值返回 | 否 | 是 |

本章后面将详细介绍将数组作为参数传递。

## 声明和访问数组的示例

让我们来看一些声明和访问数组的具体示例。以下是程序可能用于分析公寓楼入住率的声明：

```
const int BUILDING_SIZE = 350; // Number of apartments
int occupants[BUILDING_SIZE]; // occupants[i] is the number of
// occupants in apartment i
int totalOccupants; // Total number of occupants
int counter; // Loop control and index variable
```

在这种情况下，occupants 是一个包含 350 个整数元素的数组（参见图 11.4）。如果第一个公寓有 3 个住户，则 occupants[0] = 3；如果第二个公寓有 5 个住户，则 occupants[1] = 5；以此类推。如果数组中已存储了值，则以下代码将统计大楼内的住户总数：

```
totalOccupants = 0;
for (counter = 0; counter < BUILDING_SIZE; counter++)
totalOccupants = totalOccupants + occupants[counter];
```

![](img/2f70687b46b1c97cd2f65c31b526af4b_558_0.png)

第一次循环时，counter 为 0。然后我们将 totalOccupants 的内容（即 0）与 occupants[0] 的内容相加，并将结果存回 totalOccupants。接着，counter 变为 1 并进行循环测试。第二次循环迭代将 totalOccupants 的内容与 occupants[1] 的内容相加，并将结果存回 totalOccupants。现在 counter 变为 2 并进行循环测试。最终，循环将 occupants[349] 的内容加到总和中，并将 counter 增加到 350。此时，循环条件为假，控制权退出循环。

请注意，我们在数组声明和 For 循环中都使用了名为常量 BUILDING_SIZE。以这种方式使用常量，更改起来非常容易。例如，如果公寓数量从 350 变为 400，我们只需更改一行：BUILDING_SIZE 的 const 声明。如果我们使用字面值 350 代替 BUILDING_SIZE，则需要更新前面代码中的多条语句，并且可能还需要更新程序其余部分中的更多语句。

以下示例是一个使用 occupants 数组的完整程序。该程序从输入文件读取住户数据填充数组，然后允许用户交互式查询特定公寓的住户数量。

```cpp
//************************************************************
// This program allows a building owner to look up how many
// occupants are in a given apartment.
//************************************************************
#include <iostream>
#include <fstream>     // For file I/O
using namespace std;

const int BUILDING_SIZE = 10;   // Number of apartments

int main()
{
   int occupants[BUILDING_SIZE]; // occupants[1] is the number of
                                     // occupants in apartment 1
   int totalOccupants;           // Total number of occupants
   int counter;                  // Loop control and index variable
   int apt;                      // An apartment number

   ifstream inFile;           // File of occupant data (one
                               // integer per apartment)
   inFile.open("apt.dat");
   totalOccupants = 0;
   for (counter = 0; counter < BUILDING_SIZE; counter++)
   {
       inFile >> occupants[counter];
       totalOccupants = totalOccupants + occupants[counter];
   }
   cout << "No. of apts. is " << BUILDING_SIZE << endl
        << "Total no. of occupants is " << totalOccupants << endl;
   cout << "Begin apt. lookup..." << endl;
   do
   {
       cout << "Apt. number (1 through " << BUILDING_SIZE
            << ", or 0 to quit): ";
       cin >> apt;
       if (apt > 0)
           cout << "Apt. " << apt << " has " << occupants[apt-1]
                << " occupants" << endl;
   } while (apt > 0);
   return 0;
}
```

请仔细查看本程序中的最后一条输出语句。用户输入的公寓编号（apt）范围是 1 到 BUILDING_SIZE，但数组的索引范围是 0 到 BUILDING_SIZE - 1。因此，我们必须从 apt 中减去 1，以便索引到数组中的正确位置。

常量 BUILDING_SIZE 为以下测试运行更改为了 10。

apt.dat 上的输入：

3 4 0 3 4 1 1 2 3 2

输出：

![](img/2f70687b46b1c97cd2f65c31b526af4b_559_0.png)

![](img/2f70687b46b1c97cd2f65c31b526af4b_560_0.png)

### 图 11.15 salesAmt 数组

因为数组索引是整数值，我们通过给出数组中的位置来访问其元素——即第一个、第二个、第三个，以此类推。使用 `int` 索引是思考数组的最常见方式。然而，C++ 提供了更多灵活性：它允许索引为任何整型或枚举类型。（索引表达式仍必须求值为 0 到数组大小减 1 之间的整数。）下一个示例展示了索引为枚举类型值的数组。

```
enum Drink { ORANGE, COLA, ROOT_BEER, GINGER_ALE, CHERRY, LEMON };
```

```
float salesAmt[6]; // Array of 6 floats, to be indexed by Drink type
Drink flavor; // Variable of the index type
```

这里 Drink 是一个枚举类型，其中枚举常量 ORANGE、COLA、...、LEMON 的内部表示分别为 0 到 5。salesAmt 是一组六个 float 元素，表示每种饮料的美元销售额（参见图 11.5）。以下代码打印数组中的值：

```
for (flavor = ORANGE; flavor <= LEMON; flavor = Drink(flavor + 1))
cout << salesAmt[flavor] << endl;
```

以下是另一个示例：

```
const int NUM_STUDENTS = 10;
```

```
char grade[NUM_STUDENTS]; // Array of 10 student letter grades
int idNumber; // Student ID number (0 through 9)
```

grade 数组如图 11.6 所示。元素中显示了值，这意味着数组已经进行过一些处理。以下是一些简单示例，展示数组可能的用法。

- `cin >> grade[2];` 从输入流读取下一个非空白字符，并将其存储到 grade 中索引为 2 的元素。
- `grade[3] = 'A';` 将字符 'A' 赋值给 grade 中索引为 3 的元素。
- `idNumber = 5;` 将 5 赋值给索引变量 idNumber。
- `grade[idNumber] = 'C';` 将字符 'C' 赋值给 grade 中由 idNumber 索引（即 5）的元素。

![](img/2f70687b46b1c97cd2f65c31b526af4b_561_0.png)

### 图 11.6 带有值的 grade 数组

```
for (idNumber = 0; idNumber
     < NUM_STUDENTS; idNumber++)
        cout << grade[idNumber];
```

遍历 grade 数组，打印每个元素。对于此循环，输出将是 FBCAFCAACB。

```
for (idNumber = 0; idNumber
     < NUM_STUDENTS; idNumber++)
        cout << "Student " << idNumber
             << " Grade "
             << grade[idNumber] << endl;
```

遍历 grade，以更易读的形式打印每个元素。

在上一个示例中，idNumber 用作索引，但它也具有语义内容——它是学生的身份证号。输出将是

```
Student 0 Grade F
Student 1 Grade B
.
.
.
Student 9 Grade B
```

最后一个示例。假设我们想统计文本中字符的出现次数。我们可以设置一个包含 26 个位置的数组，其中每个位置都是字母表中一个字母（大写或小写）的计数器。因为数组索引必须是整数值，所以不能使用字母作为索引，那么我们如何识别字母呢？使用带有 25 个测试的 If 语句？不——幸运的是，有更好的方法。请记住，在 ASCII（或 Unicode）中，大写字母是按顺序排列的，小写字母也是按顺序排列的。如果从任何大写字母中减去 'A'，我们就得到该字母的位置

