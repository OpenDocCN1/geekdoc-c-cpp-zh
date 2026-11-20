

## 试一试 使用 lambda 表达式

![](img/285328c3dc38864544b261ce1963585c_772_0.png)

```
// Ex10_14.cpp Using lambda expressions
#include <algorithm>
#include <iostream>
#include <iomanip>
#include <iterator>
#include <ctime>
#include <cstdlib>
using namespace std; // Just to avoid a lot of using directives in the example...

// Template function to return the average of the elements in a vector
template<class T> T average(const vector<T>& vec)
{
   T sum(0);
   for_each(vec.begin(), vec.end(),
            [&sum](const T& value){ sum += value; });
   return sum/vec.size();
}

// Template function to set a vector to values beginning with start
// and incremented by increment
template<class T> void setValues(vector<T>& vec, T start, T increment)
{
   T current(start);
   generate(vec.begin(), vec.end(), [increment, &current]() -> T {
                                      T result(current);
                                      current += increment;
                                      return result;
                                    });
}

// Template function to set a vector to random values between min and max
template<class T> void randomValues(vector<T>& vec, T min, T max)
{
   srand(static_cast<unsigned int>(time(0))); // Initialize random number generator
   generate(vec.begin(), vec.end(),
            [&](){ return static_cast<T>(static_cast<double>(rand())/
            RAND_MAX*(max-min)+min); });
}

// Template function to list the values in a vector
template<class T> void listVector(const vector<T>& vec)
{
   int count = 0; // Used to control outputs per line
   for_each(vec.begin(), vec.end(),
            [&count](const T& n)->void{ cout << setw(10) << n;
                                         if(++count % 5)
                                             cout << " ";
                                         else
                                             cout << endl;});
}

int main()
{
vector<int> integerData(50);
randomValues(integerData, 1, 10); // Set random integer values
cout << "Vector contains:" << endl;
listVector(integerData);
cout << "Average value is " << average(integerData) << endl;

vector<double> realData(20);
setValues(realData, 5.0, 2.5); // Set real values starting at 5.0
cout << "Vector contains:" << endl;
listVector(realData);
cout << "Average value is " << average(realData) << endl;

return 0;
}
```

此示例生成的输出类似于以下内容：

```
Vector contains:
1 7 7 6 6
6 1 5 7 1
2 9 5 5 1
6 7 3 2 1
1 8 7 7 9
3 9 9 6 3
9 4 2 3 5
5 1 2 5 5
3 2 7 3 7
6 3 5 2 3
Average value is 4
```

```
Vector contains:
7.5 10 12.5 15
17.5 20 22.5 27.5
30 32.5 35 40
42.5 45 47.5 52.5
Average value is 28.75
```

在示例中使用随机数生成的地方，值可能会有所不同。

## 工作原理

有四个函数模板在操作 vector 容器的函数实现中使用了 lambda 表达式。按顺序，第一个模板函数 average() 通过将以下 lambda 表达式作为最后一个参数传递给 STL for_each() 函数，来计算 vector 中元素的平均值：

```
[&sum](const T& value){ sum += value; }
```

在 average() 函数中声明的 sum 变量在 lambda 中通过引用访问，以累加所有元素的总和。lambda 的参数是 value，其类型为 T 的引用，因此 lambda 会自动处理 vector 中存储的任何类型的元素。

下一个函数模板是 setValues()。它按顺序设置 vector 的元素，第一个元素设为 start，下一个设为 start+increment，再下一个设为 start+2*increment，以此类推。因此，该函数将把 vector 元素设置为任意一组等间距值。该函数调用在 algorithm 头文件中定义的 STL generate() 函数。该函数将由前两个迭代器参数定义的一系列元素设置为你指定为第三个参数的函数对象返回的值。在此例中，第三个参数是以下 lambda 表达式：

```
[increment, &current]() ->T { T result(current);
current += increment;
return result; }
```

该 lambda 不接受任何参数，但它按值访问 increment，按引用访问 current，后者用于存储要设置的下一个值。以下 lambda 表达式与上面的完全相同：

```
[=]()mutable->T { T result(current);
current += increment;
return result; }
```

第三个函数模板是 randomValues()，它将适当类型的随机值存储在 vector 的元素中。这些值将在 min 到 max 的范围内，即函数的第二个和第三个参数。

函数中的第一条语句是：

```
srand(static_cast<unsigned int>(time(0))); // Initialize random number generator
```

这调用了在 cstdlib 头文件中定义的 srand() 函数。该函数初始化由 rand() 函数（同样定义在 cstdlib 头文件中）生成的随机数序列。传递给 srand() 的参数是一个无符号整数值，作为随机数生成器的种子。相同的种子将始终产生相同的随机数序列，因此此处的参数是由 time() 函数（定义在 ctime 头文件中）返回的当前时间。每次调用时它都会返回不同的整数，因此每次调用 randomValues() 函数时，随机数序列都会不同。

randomValues() 函数调用 generate() 函数，将以下 lambda 表达式生成的值存储在 vector 中：

```
[=]() { return static_cast<T>(static_cast<double>(rand())/
RAND_MAX*(max-min)+min); }
```

作用域内的所有变量都可以通过值访问，这包括 randomValues() 函数的参数 min 和 max。RAND_MAX 常量表示 rand() 函数可以返回的最大整数，因此要返回的值的表达式计算结果将在 min 到 max 的范围内。

最后一个模板函数是 listVector()，它每行输出五个值，以此方式输出 vector 中元素的值。它使用以下 lambda 表达式作为 for_each() 函数的参数来实现此功能：

```
[count](const T& n)->void{
 cout << setw(10) << n;
 if(++count % 5)
   cout << ' ';
 else
   cout << endl;
}
```

表达式中的捕获子句按引用捕获在 listVector() 函数中定义的变量 count，该变量用于记录已处理值的数量。参数的类型为 n 的 const 引用，因此可以处理任何元素类型。lambda 的主体输出当前元素 n 的值，if 语句确保在每五个值之后向 cout 写入换行符。setw() 操作符确保值在输出中以宽度为 10 个字符的字段呈现，因此我们得到整齐美观的输出列。

在 main() 中，你首先创建一个可以存储 50 个整数的 vector，然后调用 randomValues() 将元素设置为 1 到 10 之间的随机值：

```
vector<int> integerData(50);
randomValues(integerData, 1, 10); // Set random integer values
cout << "Vector contains: " << endl;
listVector(integerData);
cout << "Average value is " << average(integerData) << endl;
```

对 listVector() 的调用每行输出五个值，如你在生成的输出中所见。上述最后一条语句调用 average() 模板函数来计算 vector 中值的平均值。在所有三个模板函数中，类型是从传递的 vector<int> 参数推导出来的，这也决定了每个函数中使用的 lambda 表达式的类型。

main() 中的下一段代码是：

```
vector<double> realData(20);
setValues(realData, 5.0, 2.5); // Set real values starting at 5.0
cout << "Vector contains: " << endl;
listVector(realData);
cout << "Average value is " << average(realData) << endl;
```

这使用了存储 double 类型值的 vector，其元素值通过 setValues() 模板设置。输出显示一切按预期工作。

## 包装 lambda 表达式

STL functional 头文件的一个扩展定义了 function<> 类模板，你可以使用它为函数对象定义包装器；这包括 lambda 表达式。function<> 模板被称为多态函数包装器，因为该模板的一个实例可以包装具有给定参数列表和返回类型的各种函数对象。我不会讨论 function<> 类模板的所有细节，但我将展示如何使用它来包装 lambda 表达式。使用 function<> 模板包装 lambda 表达式实际上为 lambda 表达式命名，这不仅提供了在 lambda 表达式内实现递归的可能性，还允许你在多个语句中使用该 lambda 表达式或传递

