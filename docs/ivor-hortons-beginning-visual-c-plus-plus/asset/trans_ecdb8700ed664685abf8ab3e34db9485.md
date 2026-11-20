

insert_iterator<T> 迭代器的构造函数需要两个参数：

```
insert_iterator<vector<int>> iter_anywhere(numbers, numbers.begin());
```

构造函数的第二个参数是一个迭代器，用于指定数据插入的位置——在此示例中为序列的起始位置。你可以以与前一个迭代器完全相同的方式使用此迭代器。以下是使用此迭代器将一系列值插入到 vector 容器中的方法：

```
for(int i = 0; i < 100; i++)
    *iter_anywhere = i + 1;
```

此循环将 1 到 100 的值插入到 numbers 容器的开头。执行此操作后，前 100 个元素将是 100、99，依此类推，直到 1。

你也可以使用 inserter() 函数来达到相同的结果：

```
for(int i = 0; i < 100; i++)
    inserter(numbers, numbers.begin()) = i + 1;
```

inserter() 的第一个参数是容器，第二个参数是标识数据插入位置的迭代器。inserter 迭代器可以与 copy() 算法配合使用，这是一种特别有用的方法。以下是如何从 cin 读取值并将其传输到 list<T> 容器：

```
list<double> values;
cout << "Enter a series of values separated by spaces"
     << " followed by Ctrl+Z or a letter to end: " << endl;
istream_iterator<double> input(cin), input_end;
copy(input, input_end, back_inserter<list<double>>(values));
```

首先，你创建一个存储 double 值的 list 容器。在输入提示之后，你为 double 类型的值创建两个输入流迭代器。第一个迭代器指向 cin，第二个迭代器是由默认构造函数创建的末尾流迭代器。你使用这两个迭代器指定 copy() 函数的输入；复制操作的目标是你在 copy() 函数的第三个参数中创建的 back inserter 迭代器。back inserter 迭代器将复制操作传输的数据添加到 list 容器 values 中。这非常强大。如果你忽略提示，只需三条语句就可以从标准输入流中读取任意数量的值并将其传输到 list 容器。

## 使用输出流迭代器

输入流迭代器模板的补充是，ostream_iterator<T> 模板提供输出流迭代器，用于将类型 T 的对象写入输出流。有两个构造函数用于创建输出流迭代器模板的实例。其中一个创建的迭代器仅将数据传输到目标流：

```
ostream_iterator<int> out(cout);
```

模板的类型参数 int 指定要处理的数据类型，而构造函数参数 cout 指定将作为数据目标的流，因此 out 迭代器可以将 int 类型的值写入标准输出流。以下是你可能使用此迭代器的方法：

```
int data[] = {1, 2, 3, 4, 5, 6, 7, 8, 9};
vector<int> numbers(data, data+9); // Contents 1 2 3 4 5 6 7 8 9
copy(numbers.begin(), numbers.end(), out);
```

由 algorithm 头文件定义的 copy() 算法将由前两个迭代器参数指定的对象序列复制到由第三个参数指定的输出迭代器。在这里，该函数将 numbers 向量中的元素复制到 out 迭代器，该迭代器将把元素写入 cout。执行此片段的结果将是：

123456789

正如你所见，这些值被写入标准输出流，中间没有空格。第二个输出流迭代器构造函数可以改进这一点：

```
ostream_iterator<int> out(cout, ", ");
```

构造函数的第二个参数是一个字符串，用作输出值的分隔符。如果你将此迭代器用作前一片段中 copy() 函数的第三个参数，输出将是：

1, 2, 3, 4, 5, 6, 7, 8, 9,

你作为第二个构造函数参数指定的分隔符字符串将在每个值之后写入流中。

让我们看看输出流迭代器在实际中是如何工作的。

## 尝试使用插入迭代器

假设你想从 cin 读取一系列整数值并将其存储在 vector 中。然后你想输出这些值及其总和。以下是使用 STL 实现此功能的方法：

![](img/285328c3dc38864544b261ce1963585c_762_0.png)

// Ex10_13.cpp
// Using stream and inserter iterators
#include <iostream>
#include <numeric>
#include <vector>
#include <iterator>
#include <string>
using std::cin;
using std::endl;
using std::vector;
using std::istream_iterator;
using std::ostream_iterator;
using std::back_inserter;
using std::accumulate;

int main()
{
   vector<int> numbers;
   cout << "Enter a series of integers separated by spaces"
<< " followed by Ctrl+Z or a letter: " << endl;
istream_iterator<int> input(cin, input_end);
ostream_iterator<int> out(cout, " ");
copy(input, input_end, back_insert_iterator<vector<int>>(numbers));
cout << "You entered the following values: " << endl;
copy(numbers.begin(), numbers.end(), out);
cout << endl << "The sum of these values is "
<< accumulate(numbers.begin(), numbers.end(), 0) << endl;
return 0;
}
```

以下是一些输出示例：

```
Enter a series of integers separated by spaces followed by Ctrl+Z or a letter:
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15 ^Z
You entered the following values:
1 2 3 4 5 6 7 8 9 10 11 12 13 14 15
The sum of these values is 120
```

## 工作原理

在创建用于存储整数的 numbers 向量并发出输入提示后，你创建三个流迭代器：

```
istream_iterator<int> input(cin, input_end);
ostream_iterator<int> out(cout, " ");
```

第一条语句创建两个输入流迭代器，用于从标准输入流读取 int 类型的值，即 input 和 input_end，后者是一个末尾流迭代器。第二条语句创建一个输出流迭代器，用于将 int 类型的值传输到标准输出流，每个输出值后跟一个单个空格作为分隔符。

数据从 cin 读取并使用 copy() 算法传输到 vector 容器：

```
copy(input, input_end, back_insert_iterator<vector<int>>(numbers));
```

你使用两个输入流迭代器 input 和 input_end 指定复制操作的数据源，而复制操作的目标是 numbers 容器的 back inserter 迭代器。因此，复制操作将通过 back inserter 将数据值从 cin 传输到 numbers 容器。

你使用另一个 copy 操作输出存储在容器中的值：

```
copy(numbers.begin(), numbers.end(), out);
```

在这里，复制的源由容器的 begin() 和 end() 迭代器指定，目标是输出流迭代器 out。因此，此操作将把 numbers 的数据写入 cout，值之间用空格分隔。

最后，你使用 accumulate() 算法在输出语句中计算 numbers 容器中值的总和：

```
cout << endl << "The sum of these values is " << accumulate(numbers.begin(), numbers.end(), 0) << endl;
```

你使用容器的 begin() 和 end() 迭代器指定要求和的值范围，总和的初始值为零。如果你想要平均值而不是总和，这也很简单，使用以下表达式：

```
accumulate(numbers.begin(), numbers.end(), 0) / numbers.size()
```

## 关于函数对象的更多内容

functional 头文件定义了一组广泛的模板，用于创建可与算法和容器一起使用的函数对象。我不会详细讨论它们，但会总结最有用的那些。用于比较的函数对象如下表所示。

| 函数对象模板 | 描述 |
| :--- | :--- |
| `less<T>` | 创建一个表示类型 `T` 对象之间 `<` 操作的二元谓词。例如，`less<string>()` 定义了一个用于比较类型 `string` 对象的函数对象。 |
| `less_equal<T>` | 创建一个表示类型 `T` 对象之间 `<=` 操作的二元谓词。例如，`less_equal<double>()` 定义了一个用于比较类型 `double` 对象的函数对象。 |
| `equal<T>` | 创建一个表示类型 `T` 对象之间 `==` 操作的二元谓词。 |
| `not_equal<T>` | 创建一个表示类型 `T` 对象之间 `!=` 操作的二元谓词。 |
| `greater_equal<T>` | 创建一个表示类型 `T` 对象之间 `>=` 操作的二元谓词。 |
| `greater<T>` | 创建一个表示类型 `T` 对象之间 `>` 操作的二元谓词。 |
| `not2<B>` | 创建一个对类型 `B` 的二元谓词取否定的二元谓词。例如，`not2(less<int>())` 创建一个用于比较类型 `int` 对象的二元谓词，如果左操作数不小于右操作数则返回 `true`。模板类型参数值 `B` 从构造函数参数的类型推导得出。 |

