

```cpp
// Insert sample integers into the vector:
integers.push_back(50);
integers.push_back(1);
```

清单 17.2 演示了如何使用 `push_back()` 动态向 `std::vector` 添加元素。

### 输入

### 清单 17.2 使用 `push_back()` 在向量中插入元素

```cpp
#include <iostream>
#include <vector>
using namespace std;

int main()
{
    vector<int> integers;

    // Insert sample integers into the vector:
    integers.push_back(50);
    integers.push_back(1);
    integers.push_back(987);
    integers.push_back(1001);

    cout << "The vector contains ";
    cout << integers.size() << " Elements" << endl;

    return 0;
}
```

### 输出

向量包含 4 个元素

### 分析

如第 9 至 12 行所示，`push_back()` 是 `vector` 类的公共成员函数，用于在动态数组末尾插入对象。请注意函数 `size()` 的用法，它返回向量中包含的元素数量。

## 列表初始化

C++ 提供了类 `std::initializer_list<>`，在受支持时，它使您能够像在静态数组中一样实例化和初始化容器中的元素。`std::vector` 与大多数其他容器一样，支持列表初始化，允许您在一行中（而不是像清单 17.2 中那样多行）带有元素地实例化向量：

```cpp
vector<int> integers = {50, 1, 987, 1001};
// alternatively:
vector<int> vecMoreIntegers {50, 1, 987, 1001};
```

## 使用 insert() 在指定位置插入元素

您使用 push_back() 在向量末尾插入元素。如果您需要在向量中间插入元素怎么办？STL 容器（包括 std::vector）都具有 insert() 函数，该函数有许多重载。

在一个重载中，您可以指定元素插入到序列中的位置：

```cpp
// insert an element at the beginning
integers.insert(integers.begin(), 25);
```

在另一个重载中，您可以指定位置以及需要插入的具有特定值的元素数量：

```cpp
// Insert 2 elements of value 45 at the end
integers.insert(integers.end(), 2, 45);
```

您还可以将一个向量的内容插入到另一个向量的选定位置：

```cpp
// Another vector containing 2 elements of value 30
vector<int> another{2, 30};
```

```cpp
// Insert two elements from another container in position [1]
integers.insert(integers.begin() + 1,
another.begin(), another.end());
```

您使用迭代器（通常由 begin() 或 end() 返回）来告诉 insert() 函数希望放置新元素的位置。

> **提示**
>
> 请注意，此迭代器也可以是 STL 算法的返回值；例如，您可以使用 `std::find()` 函数查找元素，然后在该位置插入另一个元素。插入操作会将您找到的元素向右移动。诸如 `find()` 之类的算法将在第 23 课“STL 算法”中详细讨论。

清单 17.3 演示了 `vector::insert()` 的这些形式。

### 输入

### 清单 17.3 使用 `vector::insert()` 函数在设定位置插入元素

```cpp
#include <vector>
#include <iostream>
using namespace std;

void DisplayVector(const vector<int>& inVec)
{
    for(auto element = inVec.cbegin();
        element != inVec.cend();
        ++ element)
        cout << *element << ' ';

    cout << endl;
}

int main()
{
    // Instantiate a vector with 4 elements, each initialized to 90
    vector<int> integers(4, 90);

    cout << "The initial contents of the vector : ";
    DisplayVector(integers);

    // Insert 25 at the beginning
    integers.insert(integers.begin(), 25);

    // Insert 2 numbers of value 45 at the end
    integers.insert(integers.end(), 2, 45);

    cout << "Vector after inserting elements at beginning and end : ";
    DisplayVector(integers);

    // Another vector containing 2 elements of value 30
    vector<int> another(2, 30);

    // Insert two elements from another container in position [1]
    integers.insert(integers.begin() + 1,
        another.begin(), another.end());

    cout << "Vector after inserting contents from another vector : ";
    cout << "in the middle:" << endl;
    DisplayVector(integers);

    return 0;
}
```

### 输出

向量的初始内容：90 90 90 90
在开头和结尾插入元素后的向量：25 90 90 90 90 45 45
从另一个向量插入内容后的向量：在中间：
25 30 30 90 90 90 90 45 45

### 分析

此代码演示了 insert() 函数如何允许您在容器中间插入值。第 17 行中的向量对象被实例化为包含四个元素，全部初始化为 90。以此向量为起点，您使用 vector::insert() 成员函数的各种重载形式。第 23 行展示了如何在开头添加一个元素。第 26 行展示了如何在末尾添加两个值为 45 的元素。第 35 行演示了如何将元素从一个向量插入到另一个向量的中间（在此示例中，偏移量为 1 的第二个位置）。

虽然 vector::insert() 是一个功能多样的函数，但使用 push_back() 应该是您向向量添加元素的首选方式。这是因为 insert() 是向向量添加元素的一种低效方式（当在序列末尾以外的位置添加时），因为在开头或中间添加元素会导致向量类将所有后续元素向后移动（在为末尾的元素腾出空间之后）。因此，取决于序列中包含的对象类型，此移位操作的代价可能很高，具体取决于调用的拷贝构造函数或拷贝赋值运算符。清单 17.3 中的向量用于包含 int 类型的元素，移动起来相对便宜。然而，向量类的许多其他用途可能并非如此。

### 提示

如果容器需要非常频繁地在中间进行插入，理想情况下应使用 std::list，将在第 18 课“STL list 和 forward_list”中介绍。

## 使用数组语义访问向量中的元素

可以使用以下方法访问向量中的元素：通过使用下标运算符 ([]) 的数组语义、使用成员函数 at()，或使用迭代器。清单 17.1 展示了如何创建和初始化包含 10 个元素的向量实例：

```cpp
std::vector<int> tenElements(10);
```

您可以使用这种类似数组的语法来访问和设置单个元素：

```cpp
tenElements[3] = 2011; // assign element at index 3 value 2011
```

清单 17.4 演示了如何使用下标运算符 ([]) 访问向量中的元素。

### 输入

### 清单 17.4 使用数组语义访问向量中的元素

```cpp
#include <iostream>
#include <vector>

int main()
{
using namespace std;
vector<int> integers{ 50, 1, 987, 1001 };

for(size_t index = 0; index < integers.size(); ++index)
{
cout << "Element[" << index << "] = ";
cout << integers[index] << endl;
}

integers[2] = 2011; // change value of 3rd element
cout << "\nAfter replacement: " << endl;
cout << "Element[2] = " << integers[2] << endl;

return 0;
}
```

### 输出

Element[0] = 50
Element[1] = 1
Element[2] = 987
Element[3] = 1001
替换后：
Element[2] = 2011

### 分析

在第 11、14 和 16 行中，`vector` 以与使用静态数组相同的方式使用 `vector` 的下标运算符 ([]) 来访问和赋值元素。下标运算符接受一个基于零的元素索引，与静态数组一样。请注意，第 8 行中的 `for` 循环已编程为通过与 `vector::size()` 进行比较来确保索引不会越过向量的边界。

