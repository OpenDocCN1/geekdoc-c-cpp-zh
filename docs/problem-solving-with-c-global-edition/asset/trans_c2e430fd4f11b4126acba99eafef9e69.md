

请记住，container 的类型是 `vector<int>`。

可以将向量 v 视为其数据元素的线性排列。
第一个数据元素是 v[0]，第二个数据元素是 v[1]，以此类推。
迭代器 p 是一个可以位于这些元素之一的对象。（可以将 p 视为指向这些元素之一。）迭代器可以将其位置从一个元素移动到另一个元素。如果 p 位于 v[7] 处，那么 p++ 会将 p 移动到 v[8] 处。这使得迭代器可以从第一个元素遍历到最后一个元素，但它需要找到第一个元素，并需要知道何时已经看到了最后一个元素。

可以使用运算符 == 判断一个迭代器是否与另一个迭代器位于同一位置。因此，如果你有一个指向第一个、最后一个或其他元素的迭代器，可以测试另一个迭代器，看它是否位于第一个、最后一个或其他元素处。

如果 p1 和 p2 是两个迭代器，那么比较

```
p1 == p2
```

当且仅当 p1 和 p2 位于同一元素时为真。（这类似于指针。如果 p1 和 p2 是指针，当它们指向同一事物时，这将为真。）和往常一样，!= 只是 == 的否定，因此

```
p1 != p2
```

当 p1 和 p2 不位于同一元素时为真。

成员函数 begin() 用于将迭代器定位到容器中的第一个元素。对于向量和许多其他容器类，成员函数 begin() 返回一个位于第一个元素的迭代器。（对于向量 v，第一个元素是 v[0]。）因此，

```
vector<int>::iterator p = v.begin();
```

将迭代器变量 p 初始化为位于第一个元素的迭代器。所以，遍历向量 v 中所有元素的基本 for 循环是

```
vector<int>::iterator p;
for (p = v.begin(); Boolean_Expression; p++)
Action_At_Location p;
```

停止条件所需的 Boolean_Expression 是

```
p == v.end()
```

成员函数 end() 返回一个哨兵值，可以检查迭代器是否已超过最后一个元素。如果 p 位于最后一个元素，那么在 p++ 之后，测试 p == v.end() 会从 false 变为 true。因此，使用正确 Boolean_Expression 的 for 循环是

```
vector<int>::iterator p;
for (p = v.begin(); p != v.end(); p++)
Action_At_Location p;
```

请注意，p != v.end() 只有在 p 的位置超过最后一个元素后才会从 true 变为 false。因此，v.end() 不位于任何元素。值 v.end() 是一个特殊值，用作哨兵值。它不是普通迭代器，但你可以使用 == 和 != 将 v.end() 与迭代器进行比较。值 v.end() 类似于用于标记第 13 章中讨论的那种链表末尾的值 NULL。

显示 18.1 中的以下 for 循环对名为 container 的向量使用了这种精确技术：

```
vector<int>::iterator p;
for (p = container.begin(); p != container.end(); p++)
    cout << *p << " ";
```

在迭代器 p 位置执行的操作是

```
cout << *p << " ";
```

解引用运算符 * 对 STL 容器迭代器进行了重载，因此 *p 会生成位置 p 处的元素。特别是，对于向量容器，*p 会生成迭代器 p 所在位置的元素。因此，上面的 cout 语句输出迭代器 p 所在位置的元素，整个 for 循环输出向量容器中的所有元素。

解引用运算符 *p 始终生成迭代器 p 所在位置的元素。在某些情况下，*p 生成只读访问，不允许你更改元素。在其他情况下，它允许你访问元素并可以更改元素。对于向量，*p 允许你更改 p 所在位置的元素，如显示 18.1 中的以下 for 循环所示：

```
for (p = container.begin(); p != container.end(); p++)
    *p = 0;
```

这个 for 循环遍历向量容器中的所有元素，并将所有元素更改为 0。

## 编程提示：使用 auto 简化变量声明

auto 关键字在涉及模板和迭代器时可以使你的代码更易读。声明迭代器可能非常冗长：

```
vector<int>::iterator p = v.begin();
```

我们可以使用 auto 以更紧凑的方式做到同样的事情：

```
auto p = v.begin();
```

## 陷阱：编译器问题

某些编译器在处理迭代器声明时会出现问题。你可以用不同的方式声明迭代器。例如，我们一直在使用以下方式：

```
using std::vector;
vector<char>::iterator p;
```

或者，如果你的代码只使用一种类型的迭代器，可以使用以下方式：

```
using std::vector<char>::iterator;
...
iterator p;
```

你也可以使用以下方式，但这不太理想，因为它将 std 命名空间中的所有名称引入当前声明区域，增加了名称冲突的可能性。

```
using namespace std;
...
vector<char>::iterator p;
```

还有其他类似的变体。你的编译器应该接受这些替代方案中的任何一种。但是，我们发现某些编译器只接受其中某些形式。如果某一种形式与你的编译器不兼容，请尝试另一种。

## 迭代器

迭代器是一个可以与容器一起用于访问容器中元素的对象。迭代器是指针概念的泛化，运算符 ==、!=、++ 和 -- 对迭代器的行为与对指针相同。迭代器遍历容器中所有元素的基本轮廓是

```
for (p = container.begin(); p != container.end(); p++)
    Process_Element_At_Location p;
```

STL_Container 是容器类的名称（例如 vector），type 是要存储的项目的数据类型。成员函数 begin() 返回一个位于第一个元素的迭代器。成员函数 end() 返回一个作为哨兵值的值，位于容器中最后一个元素之后的一个位置。

## 解引用

当对迭代器 p 应用解引用运算符 *p 时，它会生成迭代器 p 所在位置的元素。对于某些 STL 容器类，*p 生成只读访问，不允许你更改元素。对于其他 STL 容器类，它允许你访问元素并可以更改元素。

## 自测练习

- 1. 如果 v 是一个向量，v.begin() 返回什么？v.end() 返回什么？
- 2. 如果 p 是向量对象 v 的一个迭代器，*p 是什么？
- 3. 假设 v 是一个 int 向量。编写一个 for 循环，输出 v 的所有元素，但第一个元素除外。

## 迭代器的种类

不同的容器有不同种类的迭代器。迭代器根据对其有效的操作类型进行分类。向量迭代器是最通用的形式，即所有操作都适用于向量迭代器。因此，我们将再次使用向量容器来说明迭代器。在此示例中，我们使用一个向量对象来说明迭代器的递减和随机访问运算符。显示 18.2 展示了另一个使用名为 container 的向量对象和迭代器 p 的程序。

### 显示 18.2 双向和随机访问迭代器用法（第 1 部分，共 2 部分）

```cpp
//Program to demonstrate bidirectional and random access iterators.
#include <iostream>
#include <vector>
using std::cout;
using std::endl;
using std::vector;
int main( )
{
    vector<char> container;
    container.push_back('A');
    container.push_back('B');
    container.push_back('C');
    container.push_back('D');
    for (int i = 0; i < 4; i++)
        cout << "container[" << i << "] == "
             << container[i] << endl;
    vector<char>::iterator p = container.begin();
    cout << "The third entry is " << container[2] << endl;
    cout << "The third entry is " << p[2] << endl;
    cout << "The third entry is " << *(p + 2) << endl;
    cout << "Back to container[0].\n";
    p = container.begin();
    cout << "which has value " << *p << endl;
}
```

三种不同的表示法指代同一事物。

此表示法专用于向量和数组。

这两种方法适用于任何随机访问迭代器。

