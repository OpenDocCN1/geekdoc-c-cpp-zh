

```
addResult.flip();
cout << "The result of the flip is: " << addResult << endl;
```

## Answers for Lesson 26

### Quiz

- 1. 我会查看 www.boost.org。希望你也会！

- 2. 不，通常编写良好（且选择正确）的智能指针不会。

- 3. 当为侵入式时，它们拥有的对象需要持有它；否则，它们可以在自由存储区的共享对象中持有此信息。

- 4. 列表需要双向遍历，因此需要是双向链表。

### Exercises

- 1. object->DoSomething(); 会导致问题，因为指针在之前的复制步骤中失去了对对象的所有权。这就是 auto_ptr 被弃用且永远不应使用的原因。

- 2. 代码将如下所示：

```
#include <memory>
#include <iostream>
using namespace std;

class Fish
{
public:
    Fish() { cout << "Fish: Constructed!" << endl; }
    ~Fish() { cout << "Fish: Destructed!" << endl; }

    void Swim() const { cout << "Fish swims in water" << endl; }
};

class Carp : public Fish
{
};

void MakeFishSwim(const unique_ptr<Fish>& inFish)
{
    inFish->Swim();
}

int main()
{
    unique_ptr<Fish> myCarp(new Carp); // note this
    MakeFishSwim(myCarp);

    return 0;
}
```

由于不涉及复制步骤，且 `makeFishSwim()` 以引用方式接受参数，因此不存在对象切割问题。另请注意变量 `myCarp` 的实例化语法。如果 `makeFishSwim()` 按值而非按引用接受参数，编译将失败，因为 `unique_ptr` 不支持拷贝构造函数，并可保护你免受对象切割错误。

- 3. `unique_ptr` 不允许复制或赋值。拷贝构造函数和拷贝赋值运算符被显式标记为已删除。

## Answers for Lesson 27

### Quiz

- 1. 使用 `ofstream` 仅向文件写入。

- 2. 你将使用 `cin.get()`。请参见清单 27.7。

- 3. 你不会，因为 `std::string` 包含文本信息，你可以继续使用默认模式（即文本模式）；无需使用二进制模式。

- 4. 以检查 `open()` 是否成功。如果失败，你可能希望显示错误并暂停文件处理。

### Exercises

- 1. 你打开了文件，但在使用流或关闭它之前，没有使用 `is_open()` 检查 `open()` 是否成功。

- 2. 你不能向 `ifstream` 插入数据，因为它专为输入而非输出设计，因此不支持流插入运算符（`<<`）。

## Answers for Lesson 28

### Quiz

- 1. 一个与其他类别无二的类，但专门作为其他异常类（例如 `bad_alloc`）的基类而创建。

- 2. `std::bad_alloc`。

- 3. 这是个坏主意，因为抛出异常的原因很可能是内存不足。

- 4. 使用相同的 `catch(std::exception& exp)`，它也可用于 `bad_alloc` 类型。

### Exercises

- 1. 永远不要在析构函数中抛出异常。

- 2. 你忘记使代码具有异常安全性；它缺少 try 和 catch 块。

- 3. 不要在 catch 块中分配内存！假设 try 中分配的数据已丢失，并继续进行损害控制。

## Answers for Lesson 29

### Quiz

- 1. 要使用概念，请使用 #include <concepts> 并启用特定于 C++20 的编译器设置。

- 2. 视图是具有常数时间复制、移动和赋值操作的范围的特例。所有视图都是范围，但并非所有范围都符合成为视图的标准。

- 3. 适配器。

### Exercises

- 1. 它无法编译，因为 DisplayView() 已被概念 ranges::view 约束，只能接受视图类型的参数，如下所示：

```cpp
template<ranges::view T>
void DisplayView(T& view)
{
    for (auto element : view)
        cout << element << ' ';
    cout << endl;
}
```

变量 nums 的类型是 vector<int>。它是一个范围，但不是视图。

- 2. 如果你希望 DisplayView() 能够处理 vector<int> 之类的集合/范围，则需要相应地修改控制概念（也许还要更改名称）：

```cpp
template<ranges::range T>
void DisplayRange(T& view)
{
    for (auto element : view)
        cout << element << ' ';
    cout << endl;
}
```

- 3. 该视图将结合 reverse、transform 和 take：

```
auto viewSquare3Rev = nums | views::reverse | views::take(3)
| views::transform([] (auto num) {return num * num; });
```

可运行的示例：

```
#include <ranges>
#include <vector>
#include <iostream>
using namespace std;
// concept ranges::view limits parameter type to view
// template<ranges::view T>
void DisplayView(T& view)
{
    for (auto element : view)
        cout << element << ' ';
    cout << endl;
}
int main()
{
    vector<int> nums {1, 5, 202, -99, 42, 50};
    auto viewAllElements = nums | std::views::all;
    cout << "View of all elements in the collection: ";
    DisplayView(viewAllElements);
    auto viewSquare3Rev = nums | views::reverse | views::take(3)
    | views::transform([] (auto num) {return num * num; });
    cout << "View square of numbers, ignoring first three: ";
    DisplayView(viewSquare3Rev);
    return 0;
}
```

## Answers for Lesson 30

### Exercise

- 1. 如果 `main()` 在清单 30.1 中未调用 `join()`，主线程可能会在工作线程之前终止。

## Answers for Lesson 31

### Exercise

- 1. 错误在于 AddNums() 未从模块导出，因此无法在 main() 中访问。使用关键字 export 修复该问题：

```
// module interface file Calculations.ixx
export module Calculations;
export int AddNums(int a, int b)
{
    return (a + b);
}
```

