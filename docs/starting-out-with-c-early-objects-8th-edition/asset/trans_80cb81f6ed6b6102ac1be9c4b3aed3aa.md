

一旦迭代器被定义并指向容器的开头，就可以通过解引用迭代器来访问容器中迭代器位置处的项目。可以通过递增迭代器使其移动到容器中的下一个项目，如果迭代器是双向的，可以通过递减它使其移动到前一个元素。例如，语句

```
cout << *iter;
iter++;
```

打印容器中元素的值，然后将迭代器移动到下一个元素。

因为结束迭代器不指向合法元素，所以值为 end() 的迭代器不应被解引用。程序 16-13 说明了在 vector 容器中使用迭代器。

## 程序 16-13

```
// This program provides a simple demonstration of the
// vector STL template.
#include <iostream>
#include <vector> // Needed to use vectors
using namespace std;

int main()
{
   vector<int> vect; // Create a vector of int

   for (int x = 0; x < 10; x++)
      vect.push_back(x*x);

   // Print everything using iterators
   vector<int>::iterator iter = vect.begin();
   while (iter != vect.end())
   {
      cout << *iter << " ";
      iter ++;
   }
   return 0;
}
```

## 程序输出

0 1 4 9 16 25 36 49 64 81

请注意程序 16-13 中包含的 vector 头文件，这是使用 vector 容器所必需的。vector 容器是 STL 中最简单的容器类型之一。在接下来的章节中，你将看到使用其他类型容器的示例。

## vector 容器

表 16-4 列出了 vector 类模板的一部分成员函数。其中一些接受迭代器作为参数，一些返回迭代器作为结果。

## 表 16-4 vector 类的选定成员函数

| 成员函数 | 描述 |
|---|---|
| at(position) | 返回 vector 中位于 position 位置的元素的值。示例：x = vect.at(5); 该语句将 vect 中位置 5 处的元素的值赋给 x。 |
| back() | 返回 vector 中最后一个元素的引用。示例：cout << vect.back() << endl; |
| begin() | 返回指向 vector 第一个元素的迭代器。示例：iter = vect.begin(); |
| capacity() | 返回在无需分配额外内存的情况下，vector 可能存储的最大元素数。（这与 size 成员函数返回的值不同。）示例：x = vect.capacity(); 该语句将 vect 的容量赋给 x。 |
| clear() | 清除 vector 中的所有元素。示例：vect.clear(); 该语句从 vect 中删除所有元素。 |
| empty() | 如果 vector 为空，则返回 true。否则，返回 false。示例：if (vect.empty()) cout << "The vector is empty."; |
| end() | 返回指向 vector 最后一个元素之后的迭代器。示例：iter = vect.end(); |
| erase(iter) | 导致由迭代器 iter 指向的 vector 元素被删除。示例：vect.erase(iter); |
| erase(iter1, iter2) | 删除由迭代器 iter1 和 iter2 指定的范围内的所有 vector 元素。示例：vect.erase(iter1, iter2); |
| front() | 返回 vector 第一个元素的引用。示例：cout << vect.front() << endl; |
| insert(iter, value) | 将元素插入 vector。示例：vect.insert(iter, x); 该语句将值 x 插入到迭代器 iter 指向的元素之前。 |

## 表 16-4 vector 类的选定成员函数（续）

| 成员函数 | 描述 |
|---|---|
| `insert(iter, n, value)` | 将 n 个 value 的副本插入 vector 中，起始位置就在迭代器 `iter` 指向的位置之前。<br>示例：<br>`vect.insert(iter, 7, x);`<br>该语句将 7 个值 x 的副本插入到迭代器 `iter` 指向的元素之前。 |
| `pop_back()` | 从 vector 中删除最后一个元素。<br>示例：<br>`vect.pop_back();`<br>该语句删除 `vect` 的最后一个元素，从而使其大小减一。 |
| `push_back(value)` | 将 `value` 存储为 vector 的新最后一个元素。如果 vector 已填满容量，则会自动调整大小。<br>示例：<br>`vect.push_back(7);`<br>该语句将 7 存储为 `vect` 的新最后一个元素。 |
| `reverse()` | 反转 vector 中元素的顺序（最后一个元素变为第一个元素，第一个元素变为最后一个元素。）<br>示例：<br>`vect.reverse();` |
| `resize(n)`<br>`resize(n, value)` | 将 vector 调整为具有 n 个元素，其中 n 大于 vector 的当前大小。如果包含可选的 `value` 参数，则每个新元素都将用该值初始化。<br>示例（当 `vect` 当前有 4 个元素时）：<br>`vect.resize(6, 99);`<br>在 vector 末尾添加两个元素，每个都初始化为 99。 |
| `size()` | 返回 `vector` 中的元素数量。<br>示例：<br>`cout << vect.size() << endl;` |
| `swap(vector2)` | 将 vector 的内容与 `vector2` 的内容进行交换。<br>示例：<br>`vect1.swap(vect2);`<br>上述语句交换 `vect1` 和 `vect2` 的内容。 |

## 算法

STL 提供的算法是作为函数模板实现的，并对容器中的元素执行各种操作。STL 中有许多算法；表 16-5 列出了其中一些。（该表仅给出一般性描述。）

## 表 16-5 STL 算法

| 算法 | 描述 |
| :--- | :--- |
| binary_search | 对对象执行二分查找，如果找到对象则返回 true，否则返回 false。<br>示例：<br>`binary_search(iter1, iter2, value);`<br>在此语句中，iter1 和 iter2 定义容器内的一组元素范围。（iter1 指向范围内的第一个元素，iter2 指向范围内最后一个元素之后的位置。）该语句对元素范围执行二分查找，搜索 value。如果找到了元素，binary_search 函数返回 true，否则返回 false。 |
| count | 返回值在范围内出现的次数。<br>示例：<br>`number = count(iter1, iter2, value);`<br>在此语句中，iter1 和 iter2 定义容器内的一组元素范围。（iter1 指向范围内的第一个元素，iter2 指向范围内最后一个元素之后的位置。）该语句返回值在元素范围内出现的次数。 |
| for_each | 为容器中的每个元素执行一个函数。<br>示例：<br>`for_each(iter1, iter2, func);`<br>在此语句中，iter1 和 iter2 定义容器内的一组元素范围。（iter1 指向范围内的第一个元素，iter2 指向范围内最后一个元素之后的位置。）第三个参数 func 是函数的名称。该语句为范围中的每个元素调用函数 func，并将元素作为参数传递。 |
| find | 查找容器中与值匹配的第一个对象，并返回指向它的迭代器。<br>示例：<br>`iter3 = find(iter1, iter2, value);`<br>在此语句中，iter1 和 iter2 定义容器内的一组元素范围。（iter1 指向范围内的第一个元素，iter2 指向范围内最后一个元素之后的位置。）该语句在元素范围内搜索 value。如果找到了 value，则函数返回指向包含它的元素的迭代器，否则返回迭代器 iter2。 |
| max_element | 返回指向范围内最大对象的迭代器。<br>示例：<br>`iter3 = max_element(iter1, iter2);`<br>在此语句中，iter1 和 iter2 定义容器内的一组元素范围。（iter1 指向范围内的第一个元素，iter2 指向范围内最后一个元素之后的位置。）该语句返回指向范围内包含最大值的元素的迭代器。 |

## 表 16-5 STL 算法（续）

| 算法 | 描述 |
| :--- | :--- |
| min_element | 返回指向范围内最小对象的迭代器。<br>示例：<br>`iter3 = min_element(iter1, iter2);`<br>在此语句中，iter1 和 iter2 定义容器内的一组元素范围。（iter1 指向范围内的第一个元素，iter2 指向范围内最后一个元素之后的位置。）该语句返回指向范围内包含最小值的元素的迭代器。 |
| random_shuffle | 随机打乱容器的元素。<br>示例：<br>`random_shuffle(iter1, iter2);`<br>在此语句中，iter1 和 iter2 定义容器内的一组元素范围。（iter1 指向范围内的第一个元素，iter2 指向范围内最后一个元素之后的位置。）该语句随机重新排序范围内的元素。 |
| sort | 对一组元素进行排序。<br>示例：<br>`sort(iter1, iter2);`<br>在此语句中，iter1 和 iter2 定义容器内的一组元素范围。（iter1 指向范围内的第一个元素，iter2 指向范围内最后一个元素之后的位置。）该语句按升序对范围内的元素进行排序。 |

> 注意：STL 算法需要包含 algorithm 头文件。

程序 16-14 演示了 random_shuffle、sort 和 binary_search 算法模板的使用。

## 程序 16-14

```
// This program provides a simple demonstration of the
// STL algorithms.

#include <iostream>
#include <vector> // Include the vector header
#include <algorithm> // Required for STL algorithms
using namespace std;

int main()
{
    vector<int> vect; // Define a vector object
    // Use push_back to push values into the vector

