

```
while (true) {
    cout << "Enter a number to add (0 to stop): ";
    cin >> num;
    if (num == 0) {
        break;
    }
    myVector.push_back(num);
}
while (true) {
    cout << "Enter a number to lookup (0 to stop): ";
    cin >> num;
    if (num == 0) {
        break;
    }
    auto end = myVector.end();
    auto it = find(myVector.begin(), end, num);
    if (it == end) {
        cout << "Could not find " << num << endl;
    } else {
        cout << "Found " << *it << endl;
    }
}
return 0;
```

来自 AlgorithmOverview/Find.cpp 的代码片段

对 find() 的调用使用 myVector.begin() 和 end 作为参数，其中 end 在此示例中定义为 myVector.end()，即 myVector。为了搜索向量的所有元素。如果你想在子范围内搜索，可以更改传递给 find() 方法的第一个参数以及 end 迭代器的值。

以下是程序的示例运行：

```
Enter a number to add (0 to stop): 3
Enter a number to add (0 to stop): 4
Enter a number to add (0 to stop): 5
Enter a number to add (0 to stop): 6
Enter a number to add (0 to stop): 0
Enter a number to lookup (0 to stop): 5
Found 5
Enter a number to lookup (0 to stop): 8
Could not find 8
Enter a number to lookup (0 to stop): 4
Found 4
Enter a number to lookup (0 to stop): 2
Could not find 2
Enter a number to lookup (0 to stop): 0
```

某些容器，例如 map 和 set，提供其自身的 find() 版本作为类方法。

> 如果容器提供的方法与通用算法具有相同的功能，则应使用该方法，因为它更快。例如，通用 find() 算法以线性时间运行，即使在 map 迭代器上也是如此，而 map 上的 find() 方法以对数时间运行。

find_if() 与 find() 类似，只不过它接受一个谓词函数回调，而不是一个简单的匹配元素。谓词返回 true 或 false。find_if() 算法在范围内的每个元素上调用谓词，直到谓词返回 true，在这种情况下，find_if() 返回指向该元素的迭代器。以下程序从用户读取测试分数，然后检查是否有任何分数是“完美”的。完美分数是 100 分或更高的分数。该程序与前一个示例类似。仅突出显示差异。

```
bool perfectScore(int num)
{
    return (num >= 100);
}

int main()
{
    int num;
    vector<int> myVector;
    while (true) {
        cout << "Enter a test score to add (0 to stop): ";
        cin >> num;
        if (num == 0) {
            break;
        }
        myVector.push_back(num);
    }

    auto end = myVector.end();
    auto it = find_if(myVector.begin(), end, perfectScore);
    if (it == end) {
        cout << "No perfect scores" << endl;
    } else {
        cout << "Found a \"perfect\" score of " << *it << endl;
    }

    return 0;
}
```

来自 AlgorithmOverview/FindIf.cpp 的代码片段

该程序将 perfectScore() 函数的指针传递给 find_if() 算法，然后该算法在每个元素上调用它，直到返回 true。

以下是使用 C++11 Lambda 表达式的相同示例。它让你初步了解 Lambda 表达式的强大功能。不要担心它们的语法。本章后面将详细解释它们。注意 perfectScore() 函数的缺失。

```
int num;
vector<int> myVector;
while (true) {
    cout << " Enter a test score to add (0 to stop): ";
    cin >> num;
    if (num == 0) {
        break;
    }
    myVector.push_back(num);
}
auto end = myVector.end();
auto it = find_if(myVector.begin(), end, [](int i) { return i >= 100; });
if (it == end) {
    cout << " No perfect scores" << endl;
} else {
    cout << " Found a \'perfect\' score of " << *it << endl;
}
```

不幸的是，STL 没有提供 find_all() 或返回与谓词匹配的所有实例的等效算法。第 17 章将向你展示如何编写自己的 find_all() 算法。

## accumulate 算法

计算容器中所有元素的总和或其他算术量通常很有用。accumulate() 函数正是如此。在其最基本的形式中，它计算指定范围内元素的总和。例如，以下函数计算向量中一系列整数的算术平均值。算术平均值仅仅是所有元素的总和除以元素的数量。

```
#include <numeric>
#include <vector>
using namespace std;
double arithmeticMean(const vector<int>& nums)
{
    double sum = accumulate(nums.begin(), nums.end(), 0);
    return sum / nums.size();
}
```

请注意，accumulate() 声明在 <numeric> 中，而不是在 <algorithm> 中。accumulate() 算法将其第三个参数作为总和的初始值，在此示例中应为 0（加法的单位元）以开始新的总和。

accumulate() 的第二种形式允许调用者指定要执行的操作，而不是默认的加法。此操作采用二元回调的形式。假设你想计算几何平均值，即序列中所有数字的乘积的大小倒数次方。在这种情况下，你希望使用 accumulate() 计算乘积而不是总和。你可以这样写：

```
#include <numeric>
#include <vector>
#include <cmath>
using namespace std;
int product(int num1, int num2)
{
    return num1 * num2;
}
double geometricMean(const vector<int>& nums)
{
    double mult = accumulate(nums.begin(), nums.end(), 1, product);
    return pow(mult, 1.0 / nums.size());
}
```

来自 AlgorithmOverview/Accumulate.cpp 的代码片段

请注意，product() 函数作为回调传递给 accumulate()，并且累积的初始值为 1（乘法的单位元），而不是 0。

为了让你再次了解 C++11 Lambda 表达式的强大功能，geometricMean() 函数可以这样写，而无需使用 product() 函数：

```
double geometricMeanLambda(const vector<int>& nums)
{
    double mult = accumulate(nums.begin(), nums.end(), 1,
                            [](int num1, int num2){ return num1 * num2; });
    return pow(mult, 1.0 / nums.size());
}
```

来自 AlgorithmOverview/Accumulate.cpp 的代码片段

本章后面你将学习如何在 geometricMean() 函数中使用 accumulate()，而无需编写函数回调或 Lambda 表达式。

## Lambda 表达式

C++11 添加了一种称为 *Lambda 表达式* 的新功能。这允许你内联编写匿名函数，消除了编写单独函数或函数对象的需要，并使代码更易于理解。

### 语法

Lambda 表达式的语法如下：

```
[capture_block](parameters) mutable exception_specification -> return_type (body)
```

Lambda 表达式包含以下部分：

- **捕获块：** 指定如何从封闭作用域捕获变量并在 Lambda 表达式的主体中使其可用。在下一节中解释。

- **参数：**（可选）Lambda 表达式的参数列表。如果不需要任何参数且未指定 `mutable`、异常规范和返回类型，则可以省略此列表。省略返回类型仅在 return_type 项目说明的某些情况下允许。

- 例如：`[] (return 10);`

参数列表与普通函数的参数列表类似，有以下区别：

- 参数不能有默认值。

- 不允许可变长度参数列表。

- 不允许未命名参数。

- **可变：**（可选）如果从封闭作用域按值捕获变量，则这些变量的副本将在 Lambda 表达式的主体中可用。这些副本默认标记为 `const`，这意味着 Lambda 主体不能更改这些副本的值。如果 Lambda 表达式标记为 `mutable`，则这些副本不是 `const`，主体可以修改这些局部副本。

- **异常规范：**（可选）可用于指定 Lambda 表达式的主体可以抛出哪些异常。

- **返回类型：**（可选）返回值的类型。如果省略 `return_type` 部分，编译器将按以下方式决定返回类型：

  - 如果 Lambda 表达式的主体采用以下形式：
    `{ return expression; }`
    则 `expression` 的类型将成为 Lambda 表达式的 `return_type`。

  - 否则，`return_type` 为 `void`。

以下示例演示了你可以创建 Lambda 表达式并立即执行它。该行定义了一个没有返回类型且没有任何参数的 Lambda 表达式。

