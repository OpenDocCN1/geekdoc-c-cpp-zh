

```cpp
31      numOffices = count;
32      details[count];
33  }
34
35  // Calculate average sales
36  averageSales = totalSales / numOffices;
37
38  // Display total and average
39  printf("Total sales are %.2f\n", totalSales);
40  printf("The average sales are %.2f\n", averageSales);
41
42  cout << "The total sales are " << endl;
43  cout << "The total sales are " << endl;
44  cout << "The total sales are " << endl;
45  cout << "The total sales are " << endl;
46
47  // Display figures for offices performing below the average
48  cout << "The following offices have below-average sales figures." << endl;
49
50  for (int office = 0; office < numOffices; office++)
51  {
52      if (sales[office] < averageSales)
53          cout << "Office " << (office + 1)
54               << " is $" << sales[office] << endl;
55  }
56
57  return 0;
58 }
```

```
**Program Output**
Total sales are 895669.00
The average sales are 179749.98

The following offices have below-average sales figures.
Office 1 84245.00
Office 2 83345.00
Office 3 162456.00
Office 4 154359.00
Office 5 154675.00
```

让我们来看看程序8-11中的几个关键点。首先，看看第29行。这一行控制while循环并读取数据。

while (count < SIZE && dataIn >> sales[count])

只要count小于数组的大小且从文件中成功读取一个数据值（即未到达文件末尾），循环就会重复。while循环测试表达式的第一部分防止循环在数组边界之外写入。如果文件中没有更多数据可读，测试表达式的第二部分会停止循环。

回顾第4章，`eof`运算符执行短路求值，因此`while`循环测试表达式的第二部分`dataIn >> sales[count]`只有在`count`小于`SIZE`时才会执行。第17行定义的sales数组有空间存储最多20个值，但因为数据文件只包含12个值，`while`循环在读取这12个项目后终止。

请注意，`count`（即`while`循环控制变量）除了控制循环执行外，还承担两个用途。因为它初始化为0，并且每次循环迭代时递增1，所以它记录下一个读取的项目应存储在哪个数组位置，从而正确地将`sales.dat`文件中的12个值存储在数组位置0到11中。它还记录读入的值的数量。在我们的示例运行中，循环终止时`count`为12，等于读取的项目数。

我们说过，当数据值需要被查看多次时，使用数组特别有帮助。程序8-11中正好发生了这种情况。第30行的语句将每个存储的数据添加到它正在累加的所有值的总和中。这个总和后来在第37行用于计算所有存储值的平均值，在第49到53行中，存储的数据再次被检查以与平均值进行比较，如果低于平均值则显示出来。

随着你继续编程，你会遇到许多需要多次检查数据值的其他算法，你会发现有许多情况，数组是组织和存储数据特别有用的方法。

## 处理字符串

字符串在内部存储为字符数组。它们与其他数组不同之处在于，元素既可以被视为一组单个字符，也可以被用作单个实体。以下示例代码定义了一个字符串对象，并将其视为单个实体，将其作为一个单元进行输入和显示。

```
string name;
cout << "Enter your name: ";
cin >> name;
cout << "Hello, " << name << endl;
```

事实上，字符串通常就是这样被处理和处理的——作为单个实体。但是，C++提供了使用下标对其进行索引的能力，就像任何其他数组一样，因此如果需要，可以一次处理一个字符。如果你想存储前面代码段中的名称，它将存储在同一个字符串对象中，如图8-11所示。

## 图 8-11

| *a* | *a* | *a* | *a* | *a* | *a* |
|---|---|---|---|---|---|
| 0x0000 | 0x0001 | 0x0002 | 0x0003 | 0x0004 | 0x0005 |
| [0] | [1] | [2] | [3] | [4] | [5] |

注意：字符串对象和C字符串都存储为内存中连续字节的字符，如图8-11所示。字符串常量和C字符串通过在字符串最后一个字符后的内存字节中放置`'\0'`（表示空终止符）来终止。但是，无法保证字符串对象在未来版本的C++中将如何实现。因此，永远不要假设字符串对象会使用空终止符，但也绝不能安全地假设它们会以这种方式终止。

如果我们想像常规数组一样逐个字符处理字符串，也可以这样做。例如，语句 cout << name[0]; 将打印字母H，依此类推。

程序8-12说明了字符处理。它读取一个字符串，然后计算字符串中的元音字母数量。字符串类成员函数`length()`用于确定字符串中有多少个字符。

## 程序 8-12

```
// This program illustrates how a string can be processed as an array
// of individual characters. It reads in a string, then counts the
// number of vowels in the string.
//

#include <iostream>
#include <string> // Needed to use string objects
#include <cctype> // Needed for the toupper function
using namespace std;

int main()
{
    char ch;
    int vowelCount = 0;
    string sentence;

    cout << "Enter any sentence you wish and I will\n";
    cout << "tell you how many vowels are in it.\n";
    getline(cin, sentence);

    for (int i = 0; i < strlen(userString); i++)
    {
    // Make a copy of the next character and assign it to ch
    ch = tolower(userString[i]);

    // If the character is a vowel, increment vowelCount
    switch (ch)
    {
    case 'a':
    case 'e':
    case 'i':
    case 'o':
    case 'u': vowelCount++;
    }

    // Count 'y' as a vowel if 'y' or 'Y' exists in the sentence, last
    }
    return 0;
    }
```

```
Program Output with Example Input Shown in Bold
Enter a sentence: I love to eat cake
How many vowels are in it?
The quick brown fox jumped over the lazy dog [Enter]
There are 12 vowels in the sentence.
```

第12章介绍了更多字符串处理的示例。

## 8.6 使用平行数组

### 概念：通过使用相同的下标，你可以建立两个或多个数组中存储的数据之间的关系。

有时，将相关数据存储在两个或多个数组中很有用。当相关数据的数据类型不同时，这尤其有用。我们在程序8-6和8-7中这样做了，其中name数组存储了12个月的名称，days数组存储了给定月份的天数。月份名称及其天数通过具有相同的下标而相关。例如，当name数组在months[0]元素中存储'January'时，days数组在days[0]元素中存储31。

当两个或多个数组中存储的数据项以这种方式相关时，这些数组称为平行数组。程序8-13是工资程序的一个变体，使用了平行数组。一个数组存储每位员工的工作小时数，一个double数组存储每位员工的时薪。

## 程序 8-13

```
// This program stores employee hours worked and hourly pay rates
// in two parallel arrays.
#include <iostream>
#include <iomanip>
using namespace std;

int main()
{
 const int NUM_EMPS = 5;
 int hours[NUM_EMPS]; // define 2 parallel arrays
 double payRate[NUM_EMPS];
 double grossPay;

 // Get employee data.
 cout << "Enter the hours worked and hourly pay rates of "
 << NUM_EMPS << " employees.\n";

 for (int index = 0; index < NUM_EMPS; index++)
 {
 cout << "Hours worked by employee #" << (index + 1) << ": ";
 cin >> hours[index];
 cout << "Hourly pay rate for employee #" << (index + 1) << ": ";
 cin >> payRate[index];
}
```

