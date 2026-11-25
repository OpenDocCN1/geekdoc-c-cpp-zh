
添加或减去整数值。与指针一样，迭代器本质上是不安全的——无法保证它们指向有效容器中的有效元素。迭代器的使用者有责任确保不会超出容器的边界进行迭代，或解引用指向不再存在的容器的迭代器。

其余四类迭代器是随机访问迭代器的限制。双向迭代器仅支持解引用运算符 * 以及递增和递减运算符 ++ 和 --。正向迭代器进一步限制了这一点，不允许递减 --。输入迭代器和输出迭代器是正向迭代器，分别仅允许在一次遍历中从序列读取或写入序列。特定容器支持的迭代器属性取决于容器的类型。

list 模板定义在头文件 <list> 中。这种序列容器允许用户在任何位置快速插入或删除对象，但不支持随机访问。为了说明一些关键功能，请考虑下面的整数列表示例：3 首先声明一个整数列表，使用

```cpp
std::list<int> my_list;
```

此列表最初为空。列表成员函数 push_back() 将元素追加到列表末尾。如果 i 是 int，则可以通过以下方式用 1 到 10 的整数填充列表：

```cpp
for(i=1;i<=10;i++) my_list.push_back(i);
```

要访问列表中的元素，请声明一个列表迭代器，

```cpp
std::list<int>::iterator my_iter;
```

使用此迭代器，可以接着打印列表的元素，

```cpp
for(my_iter=my_list.begin();
my_iter!=my_list.end();my_iter++)
std::cout << *my_iter << ' ' << std::flush;
```

其中列表的成员函数 begin() 返回指向列表第一个元素的迭代器，而 end() 返回指向列表最后一项之后位置的迭代器。请注意，for 循环中的延续条件必须是

```cpp
my_iter!=my_list.end();
```

而不是

```cpp
my_iter < my_list.end();
```

因为列表迭代器对象不支持 < 比较。

成员函数 insert() 用于在列表中插入元素，即

```cpp
my_list.insert(my_iter,j);
```

将 j 插入到 my_iter 当前指向的元素之后。相反地，

3 有关完整功能的更详细文档，请参见例如 Lischner (2003)。包含此处讨论的代码的示例程序可以在本书网站的文件 ListExample.cpp 中找到。

```cpp
my_list.erase(my_iter); (2.14)
```

从列表中删除 `my_iter` 当前指向的元素。

`vector` 模板定义在头文件 `<vector>` 中。这种序列容器支持 `list` 支持的所有操作，并且还允许随机访问。4 因此可以通过以下方式创建一个包含 1 到 10 的整数的向量：

```cpp
std::vector<int> my_vector(10);
for(i=1;i<=10;i++) my_vector[i-1] = i; (2.15)
```

并通过以下方式打印向量中的所有元素：

```cpp
for(i=0;i<my_vector.size();i++)
    std::cout << my_vector[i] << ' ' << std::flush; (2.16)
```

其中成员函数 `size()` 返回向量中的元素数量。请注意，如 (2.15) 所示，在向量中使用随机访问运算符 `[]` 为元素赋值要求该位置已存在一个元素，这就是为什么向量被显式构造为大小为 10（而不是使用默认构造函数，否则会导致长度为零的向量）。此外，如果向量被调整大小，无论是通过显式调用成员函数 `resize()`，还是因为 `insert()` 操作隐式需要，整个向量的内容都将失效，因此通常应避免对向量进行 `resize()` 和 `insert()` 操作。

`map` 模板定义在头文件 `<map>` 中。这种关联容器存储 `keys` 和 `values` 的对，其中每个键被假设为唯一。映射中的元素可以通过使用运算符 `[]` 通过其键来访问。如果访问映射中不存在的键，则会创建带有该键的元素。因此可以通过以下方式创建一个空映射，例如键为字符串、值为双精度浮点数：

```cpp
std::map<std::string,double> my_map; (2.17)
```

并通过为唯一键赋值来填充映射中的元素，如清单 2.1 所示。

映射按升序组织其元素，默认情况下通过使用运算符 `<` 比较键来确定。5 因此，清单 2.1 末尾的 `for` 循环将按键的字母顺序遍历元素。（这是标准模板库中 `std::string` 重载运算符 `<` 的方式。）解引用映射迭代器返回一个键和相应值的 `std::pair`，分别通过 `pair` 的成员函数 `first()` 和 `second()` 访问。

4 示例程序可以在网站的文件 VectorExample.cpp 中找到。

5 可以修改此行为（有关详细信息，请参见例如 Lischner (2003)），但这超出了本讨论的范围。

## 2.1.5 <algorithm> 头文件

此头文件定义了各种通用算法函数模板，特别是那些作用于迭代器的模板，但也包括诸如两个值的最小值或最大值等标准操作，分别声明为

```cpp
template <typename T>
const T& max(const T& a, const T& b);
```

同样，要交换同类型两个变量的值，请使用模板

```cpp
template <typename T>
void swap(T& a,T& b);
```

作为作用于迭代器的算法示例，假设希望将函数 f 应用于容器中给定范围内的每个元素，该范围由指向范围内第一个元素和最后一个元素之后位置的输入迭代器给出。可以使用

```cpp
template <typename Iter, typename Func> Func
for_each(Iter first, Iter last, Func f);
```

请注意，函数对象（仿函数）被传入 for_each 并按值返回，因此它必须具有有效的拷贝构造函数。作为示例，清单 2.2 中的类模板实现了一个仿函数，当应用于范围内的每个元素时，它会计算该元素集合中每个值的出现次数。typedef 运算符 std::map<T,int>::iterator 被重载以允许访问包含结果的映射：计数完成后。清单 2.3 显示了如何使用 for_each() 模板函数将仿函数应用于整数列表。6

6 有关完整可运行的源代码，请参见网站上的 for_eachExample.cpp。

```cpp
template <typename T>
class number_of_occurrences {
private:
    std::map<T,int> count_occurrences;
public:
    inline void operator()(const T &x) {
        count_occurrences[x]++;
    }
    inline operator std::map<T,int>&() {
        return count_occurrences;
    }
};
```

清单 2.2: 用于计算元素集合中值出现次数的仿函数

```cpp
int main(int argc,char *argv[])
{
    int i;
    // Declare list.
    std::list<int> my_list;
    // Fill with integers 1 to 10.
    for (int i=1;i<10;i++) my_list.push_back(i);
    // Append another 5 and another 3
    my_list.push_back(5);
    my_list.push_back(3);
    // instantiate counting functor
    number_of_occurrences<int> f;
    // count occurrences of each integer using the for_each
    // algorithm template
    number_of_occurrences<int> g =
        for_each(my_list.begin(),my_list.end(),f);
    // Print number of occurrences of each integer
    std::map<int,int>::iterator my_itr;
    for (my_itr=occurrences.begin(); my_itr!=occurrences.end();my_itr++)
        std::cout << "The integer " << my_itr->first
        << " occurs " << my_itr->second
        << " times in the list. " << std::endl;
}
```

清单 2.3: 使用 for_each() 计算元素集合中值出现次数

本章及后续章节中讨论的部分代码还使用了 sort 函数模板，例如

```cpp
template <typename RandIter>
void sort(RandIter first,RandIter last);   (2.21)
