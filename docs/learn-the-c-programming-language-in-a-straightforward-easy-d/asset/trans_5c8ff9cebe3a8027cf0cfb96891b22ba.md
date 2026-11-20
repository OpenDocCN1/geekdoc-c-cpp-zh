

{
    std::cout << "Element found: " << *result;
}
else
{
    std::cout << "Element not found.";
}
}

如果找到该元素，函数将返回指向容器中第一个匹配元素的迭代器。如果未找到该值，函数将返回 end() 迭代器。

除了使用容器的 begin() 和 end() 成员函数外，我们还可以使用独立的 std::begin(container_name) 和 std::end(container_name) 函数：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>
#include <iterator>
```

```cpp
int main()
{
    std::vector<int> v = { 1, 5, 2, 15, 3, 10 };
    auto result = std::find(std::begin(v), std::end(v), 5);

    if (result == std::end(v))
    {
        std::cout << "Element found: " << *result;
    }
    else
    {
        std::cout << "Element not found.";
    }
}
```

还有一个接受谓词的条件式 std::find_if 函数。根据谓词的值，该函数会对谓词返回 true 的元素执行搜索。我们将在后续章节讨论 lambda 表达式时详细介绍这一点。

### 38.4.3 std::copy

std::copy 函数将元素从一个容器复制到另一个容器。它可以将标记为 [starting_position_iterator, ending_position_iterator) 的元素范围从起始容器复制到目标容器中标记为 (destination_position_iterator) 的特定位置。该函数在 <algorithm> 头文件中声明。在复制元素之前，我们需要通过向 vector 的构造函数提供大小来在目标向量中预留足够的空间。示例：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> copy_from_v = { 1, 2, 3, 4, 5 };
    std::vector<int> copy_to_v(5); // reserve the space for 5 elements
    std::copy(copy_from_v.begin(), copy_from_v.end(), copy_to_v.begin());

    for (auto el : copy_to_v)
    {
        std::cout << el << '\n';
    }
}
```

说明：我们定义一个名为 copy_from_v 的源向量，并用一些值对其进行初始化。然后我们定义一个 copy_to_v 目标向量，并通过向其构造函数提供数字 5 来为其预留足够的空间以容纳元素。接着，我们将源向量从开头到结尾的所有元素复制到目标向量的开头。若仅复制前 3 个元素，则使用由 copy_from_v.begin() 和 copy_from_v.begin() + 3 标记的适当范围。并且我们只需在目标向量中为 3 个元素预留空间：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> copy_from_v = { 1, 2, 3, 4, 5 };
    std::vector<int> copy_to_v(3);
    std::copy(copy_from_v.begin(), copy_from_v.begin() + 3, copy_to_v.begin());
    for (auto el : copy_to_v)
    {
        std::cout << el << '\n';
    }
}
```

### 38.4.4 最小和最大元素

要查找容器中的最大元素，我们使用在 <algorithm> 头文件中声明的 std::max_element 函数。该函数返回指向容器中最大元素的迭代器：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    auto it = std::max_element(std::begin(v), std::end(v));
    std::cout << "The max element in the vector is: " << *it;
}
```

同样，要查找容器中的最小元素，我们使用 `std::min_element` 函数，该函数返回指向容器中最小元素或范围的迭代器：

```cpp
#include <iostream>
#include <vector>
#include <algorithm>

int main()
{
    std::vector<int> v = { 1, 2, 3, 4, 5 };
    auto it = std::min_element(std::begin(v), std::end(v));
    std::cout << "The min element in the vector is: " << *it;
}
```

## 第 38 章 C++ 标准库与朋友

### 38.5 Lambda 表达式

Lambda 表达式，简称 lambda，就是所谓的匿名函数对象。函数对象（或仿函数）是可以像函数一样调用的类的对象。要能够像调用函数一样调用对象，我们必须为我们的类重载函数调用运算符 ()：

```cpp
#include <iostream>
class MyClass
{
public:
    void operator()()
    {
        std::cout << "Function object called." << '\n';
    }
};
int main()
{
    MyClass myobject;
    myobject(); // invoke the function object
}
```

函数对象可以具有一个或多个参数；在此示例中，有一个名为 x 的参数：

```cpp
#include <iostream>
class MyClass
{
public:
    void operator()(int x)
    {
        std::cout << "Function object with a parameter " << x << " called.";
    }
};

int main()
{
    MyClass myobject;
    myobject(123); // invoke the function object
}
```

函数对象也可以返回一个值。例如，以下函数对象用于检查参数是否为偶数：

```cpp
#include <iostream>
class MyClass
{
public:
    bool operator()(int x)
    {
        if (x % 2 == 0)
        {
            return true;
        }
        else
        {
            return false;
        }
    }
};

int main()
{
    MyClass myobject;
    bool isEven = myobject(123);
    if (isEven)
    {
        std::cout << "The number is even." << '\n';
    }
    else
    {
        std::cout << "The number is odd." << '\n';
    }
}
```

## 第 38 章 C++ 标准库与朋友

据说函数对象会携带它们的值。由于它们是类的对象，可以拥有随身携带的数据成员。这使它们与普通函数有所不同。

如我们所见，如果我们只需要一个简单的函数对象，重载 operator () 并编写整个类可能有些麻烦。lambda 表达式正是为此而生。Lambda 表达式是匿名/无名函数对象。Lambda 表达式的签名为：

`[captures](parameters){lambda_body};`

要定义并调用一个简单的 lambda，我们使用：

```cpp
#include <iostream>
int main()
{
    auto mylambda = []() { std::cout << "Hello from a lambda"; };
    mylambda();
}
```

在这里，我们将 lambda 表达式 []() { std::cout << "Hello from a Lambda"; } 的结果赋值给变量 mylambda。然后我们通过使用函数调用运算符 () 来调用这个 lambda。由于 lambdas 是无名函数，这里我们给它起了名字 mylambda，以便能够调用 lambda 表达式本身的代码。

## 第 38 章 C++ 标准库与朋友

要能够使用 lambda 定义所在作用域中的变量，我们需要先捕获它们。由 [] 标记的捕获部分可以按值捕获局部变量：

```cpp
#include <iostream>

int main()
{
    int x = 123;
    auto mylambda = [x]() { std::cout << "The value of x is: " << x; };
    mylambda();
}
```

在这里，我们按值捕获了局部变量 x，并在 lambda 体内使用了它。捕获变量的另一种方式是按引用，我们使用 [&name] 表示法。示例：

```cpp
#include <iostream>

int main()
{
    int x = 123;
    auto mylambda = [&x]() { std::cout << "The value of x is: " << ++x; };
    mylambda();
}
```

要捕获多个变量，我们在捕获列表中使用逗号运算符：[var1, var2]。例如，要按值捕获两个局部变量，我们使用：

```cpp
#include <iostream>

int main()
{
    int x = 123;
    int y = 456;
    auto mylambda = [x, y]() { std::cout << "X is: " << x << ", y is: " << y; };
    mylambda();
}
```

## 第 38 章 C++ 标准库与朋友

要按引用捕获两个局部变量，我们使用：

```cpp
#include <iostream>

int main()
{
    int x = 123;
    int y = 456;
    auto mylambda = [&x, &y]() { std::cout << "X is: " << ++x << ", y is: " << ++y; };
    mylambda();
}
```

lambda 可以在括号中拥有可选参数：[](param1, param2) ()。示例：

```cpp
#include <iostream>

int main()
{
    auto mylambda = [](int x, int y)
    {
        std::cout << "The value of x is: " << x << ", y is: " << y;
    };
    mylambda(123, 456);
}
```

lambda 最常用作标准库算法函数中的谓词。例如，如果我们想计算容器中偶数元素的数量，我们会将一个 lambda 提供给 std::count_if 函数。示例：

