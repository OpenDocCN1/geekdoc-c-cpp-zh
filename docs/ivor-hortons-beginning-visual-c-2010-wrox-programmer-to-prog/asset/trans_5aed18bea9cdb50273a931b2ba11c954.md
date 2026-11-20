

注意：Microsoft Visual C++ 库对 STL 的实现将 vector<>::size_type 定义为 size_t。size_t 是一种无符号整数类型，也是 sizeof 运算符结果的类型。你可以使用 auto 关键字来指定上述片段中 cap 的类型。

如果 size() 函数返回的值为零，则显然该向量不包含任何元素；因此，你可以将其用作测试空向量的条件。你也可以为向量调用 empty() 函数来进行此测试：

```
if(vector.empty())
    cout << "No more elements in the vector."
```

empty() 函数返回 bool 类型的值，当向量为空时为 true，否则为 false。

你不太可能经常需要它，但可以通过调用向量的 max_size() 函数来发现向量中可能的最大元素数量。例如：

```
vector<string> strings;
cout << "Maximum length of strings vector: " << strings.max_size();
```

执行此片段将产生以下输出：

```
Maximum length of strings vector: 153391689
```

最大长度由 max_size() 函数作为值返回，在此示例中为 vector<string>::size_type 类型。请注意，向量的最大长度将取决于向量中存储的元素类型。如果你尝试使用存储 int 类型值的向量，将获得 1073741823 作为最大长度；而对于存储 double 类型值的向量，则为 536870911。

你可以通过调用向量的 resize() 函数来更改其大小，该函数可以增加或减少向量的大小。如果你指定的新大小小于当前大小，则将从向量末尾删除足够的元素以将其减小到新大小。如果新大小大于旧大小，则将在向量末尾添加新元素以将其长度增加到新大小。以下代码说明了这一点：

```
vector<int> values(5, 66); // Contains 66 66 66 66 66
values.resize(7, 88); // Contains 66 66 66 66 66 88 88
values.resize(10); // Contains 66 66 66 66 66 88 88 0 0
values.resize(4); // Contains 66 66 66 66
```

resize() 的第一个参数是向量的新大小。第二个参数（如果存在）是用于需要添加以达到新大小的新元素的值。如果你正在增加大小且未指定用于新元素的值，则将使用默认值。对于存储类类型对象的向量，默认值将是由该类的无参构造函数生成的对象。

你可以通过以下可运行示例来探索向量的大小和容量。

## 试一试：探索向量的大小和容量

在此示例中，你将尝试一些之前见过的创建向量的方法，并且还将看到在添加元素时容量如何变化。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_698_0.png)

```cpp
// Ex10_01.cpp
// Exploring the size and capacity of a vector
#include <iostream>
#include <vector>
#include <algorithm>
using std::endl;
using std::cout;
using std::vector;

// Template function to display the size and capacity of any vector
template<class T>
void listInfo(vector<T>& vw)
{
  cout << "Container capacity: " << vw.capacity()
       << " Size: " << vw.size() << endl;
}

int main()
{
  // Basic vector creation
  vector<double> data;
  listInfo(data);

  cout << endl << "After calling reserve(100):" << endl;
  data.reserve(100);
  listInfo(data);

  // Create a vector with 10 elements and initialize it
  vector<int> numbers(10,-1);
  cout << endl << "The initial values are:";
  for(vector<int>::size_type i = 0; i<numbers.size(); i++)
    cout << " " << numbers[i];

  // See how adding elements affects capacity increments
  auto oldC = numbers.capacity(); // Old capacity
  auto newC = oldC;               // New capacity after adding element
  cout << endl << endl;
  listInfo(numbers);
  for(int i = 0; i<1000 ; i++)
  {
    numbers.push_back(2*i);
    newC = numbers.capacity();
    if(oldC != newC)
    {
      oldC = newC;
      listInfo(numbers);
    }
  }
  return 0;
}
```

此示例产生以下输出：

```
Container capacity: 0 size: 0
After calling reserve(100):
Container capacity: 100 size: 0
The initial values are: -1 -1 -1 -1 -1 -1 -1 -1 -1 -1
Container capacity: 10 size: 10
Container capacity: 15 size: 11
Container capacity: 22 size: 16
Container capacity: 33 size: 23
Container capacity: 49 size: 34
Container capacity: 73 size: 50
Container capacity: 109 size: 74
Container capacity: 163 size: 110
Container capacity: 244 size: 164
Container capacity: 366 size: 245
Container capacity: 549 size: 367
Container capacity: 823 size: 550
Container capacity: 1234 size: 824
```

## 工作原理

向量头文件的 #include 指令将 vector<T> 模板的定义添加到源文件中。

在 std 命名空间的 using 语句之后，你有一个 listInfo() 函数模板的定义：

```
template<class T>
void listInfo(vector<T>& vw)
{
    cout << "Container capacity: " << vw.capacity()
         << " size: " << vw.size() << endl;
}
```

此函数输出任何向量容器的当前容量和大小。使用 STL 时，你通常会发现编写函数模板非常方便。该示例展示了这有多简单。T 参数确定函数期望的参数类型。你可以使用向量容器作为参数来调用此函数。将参数指定为引用类型 vector<T>&，使函数体中的代码能够直接访问你作为参数传递给函数的容器。如果你将参数指定为 vector<T> 类型，则每次调用函数时都会复制参数，对于大型向量容器来说，这可能是一个耗时的过程。

main() 中的第一个操作是创建一个向量并输出其大小和容量：

```
vector<double> data;
listInfo(data);
```

从输出中可以看出，该容器的大小和容量均为零。添加元素需要分配更多空间。接下来你为容器调用 reserve() 函数：

```
data.reserve(100);
```

从输出中可以看出，容量现在为 100，大小为零。换句话说，容器不包含任何元素，但已分配可容纳多达 100 个元素的内存。只有在添加第 101 个元素时，容量才会自动增加。

接下来你使用此语句创建另一个容器：

```
vector<int> numbers(10,-1);
```

这将创建一个包含 10 个元素的容器，每个元素均初始化为 -1。为了证明情况确实如此，你将使用以下循环输出容器中的元素：

```
for(vector<int>::size_type i = 0; i<numbers.size(); i++)
    cout << " * " << numbers[i];
```

循环变量 i 的上限是容器 size() 函数返回的值（当前存储的元素数量）。如你所见，在循环内，你以与普通数组相同的方式访问容器元素。

或者，你可以使用 auto 关键字编写循环：

```
for(auto i = 0; i<numbers.size(); i++)
    cout << " * " << numbers[i];
```

你也可以使用迭代器来访问元素。使用迭代器输出元素的循环如下所示：

```
for(auto iter = numbers.begin(); iter < numbers.end(); iter++)
    cout << " * " << *iter;
```

循环变量是一个名为 iter 的迭代器，类型为 vector<int>::iterator，你将其初始化为 begin() 函数返回的迭代器。在每次循环迭代中递增，当它达到 numbers.end()（指向最后一个元素之后的位置）时循环结束。请注意，你如何像解引用指针一样解引用迭代器以获取元素的值。

main() 中的其余语句演示了在添加元素时向量容量如何增加。前两个语句设置存储当前容量和添加元素后新容量的变量：

```
auto oldC = numbers.capacity(); // Old capacity
auto newC = oldC; // New capacity after adding element
```

显示初始大小和容量后，你将执行以下循环：

```
for(int i = 0; i<1000 ; i++)
{
    numbers.push_back(2*i);
    newC = numbers.capacity();
}
```

