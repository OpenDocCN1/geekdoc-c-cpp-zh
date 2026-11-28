

将迭代器放入某个STL容器中，或将指针放入数组中。无论哪种情况，为便于表述，我们将T称为迭代器类型。请注意，begin_iter和end_iter指定容器内的起始和结束位置，且递增运算符++知道如何在该容器内从一个位置移动到下一个位置。因此，无需第三个参数来指定容器本身。您可以在程序16-13的代码清单中看到print函数的代码。

同一程序的main函数演示了print函数的两种用法，一种用于字符串数组，另一种用于int向量。

## 程序 16-13

```
1 // This program demonstrates how iterators and related concepts can
2 // be used to write code that works with arrays and STL containers.
3 #include <algorithm>
4 #include <iostream>
5 #include <string>
6 #include <vector>
7 using namespace std;
8
9 //******************************************************************
10 // This function will print a range of *
11 // values from an array or container. *
12 //******************************************************************
13 template<typename T>
14 void print(T begin_iter, T end_iter)
15 {
16 auto iter = begin_iter;
17 while (iter != end_iter)
18 {
19 cout << *iter << " ";
20 iter++;
21 }
22 cout << endl;
23 }
24
25 int main()
26 {
27 // Print an array of strings
28 string names[] = { "Anna", "Bob", "Chuck" };
29 print(begin(names), end(names));
30
31 // Print a vector of integers
32 vector<int> vec{ 10, 20, 30 };
33 print(begin(vec), end(vec));
34
35 return 0;
36 }
37
```

程序输出

Anna Bob Chuck
10 20 30

## vector 容器

表16-4列出了vector类模板的一部分成员函数。其中一些接受迭代器作为参数，另一些则返回迭代器作为结果。

## 表 16-4 vector 类的选定成员函数

| 成员函数 | 描述 |
|---|---|
| at(position) | 返回向量中位于position位置的元素的值。示例：x = vect.at(5); 该语句将vect中位置5处的元素的值赋给x。 |
| back() | 返回向量中最后一个元素的引用。示例：cout << vect.back() << endl; |
| begin() | 返回指向向量第一个元素的迭代器。示例：iter = vect.begin(); |
| capacity() | 返回在无需分配额外内存的情况下可存储在向量中的元素的最大数量。（这与size成员函数返回的值不同。）示例：x = vect.capacity(); 该语句将vect的容量赋给x。 |
| clear() | 清除向量中的所有元素。示例：vect.clear(); 该语句从vect中删除所有元素。 |
| empty() | 如果向量为空，则返回true；否则返回false。示例：if (vect.empty()) cout << "The vector is empty."; |
| end() | 返回指向向量最后一个元素之后位置的迭代器。示例：iter = vect.end(); |
| erase(iter) | 删除迭代器iter所指向的向量元素。示例：vect.erase(iter); |
| erase(iter1, iter2) | 删除迭代器iter1和iter2所指定范围内的所有向量元素。示例：vect.erase(iter1, iter2); |
| front() | 返回向量第一个元素的引用。示例：cout << vect.front() << endl; |
| insert(iter, value) | 向向量中插入一个元素。示例：vect.insert(iter, x); 该语句在迭代器iter所指向的元素之前插入值x。 |
| insert(iter, n, value) | 从迭代器iter所指向的位置之前开始，向向量中插入n个value的副本。示例：vect.insert(iter, 7, x); 该语句在迭代器iter所指向的元素之前插入七个值x的副本。 |
| pop_back() | 从向量中删除最后一个元素。示例：vect.pop_back(); 该语句删除vect的最后一个元素，从而使其大小减一。 |
| push_back(value) | 将value存储为向量的新最后一个元素。如果向量已填满容量，则会自动调整大小。示例：vect.push_back(7); 该语句将7存储为vect的新最后一个元素。 |
| reverse() | 反转向量中元素的顺序（最后一个元素变为第一个元素，第一个元素变为最后一个元素）。示例：vect.reverse(); |
| resize(n)<br>resize(n, value) | 将向量调整为包含n个元素，其中n大于向量当前的大小。如果包含可选的value参数，则每个新元素都将用该值初始化。示例（假设vect当前有四个元素）：vect.resize(6, 99); 向向量末尾添加两个元素，每个都初始化为99。 |
| size() | 返回向量中的元素数量。示例：cout << vect.size() << endl; |
| swap(vector2) | 将向量的内容与vector2的内容进行交换。示例：vect1.swap(vect2); 上述语句交换vect1和vect2的内容。 |

## 算法

STL提供的算法实现为函数模板，对容器中的元素执行各种操作。STL中有许多算法；表16-5列出了其中一些。（该表仅给出一般性描述。）

## 表 16-5 STL 算法

| 算法 | 描述 |
| --- | --- |
| binary_search | 对对象执行二分查找，如果找到对象则返回true，否则返回false。示例：`binary_search(iter1, iter2, value);` 在此语句中，iter1和iter2定义容器内的一组元素范围。（iter1指向范围内的第一个元素，iter2指向范围内最后一个元素之后的位置。）该语句对元素范围执行二分查找，搜索value。如果找到了元素，binary_search函数返回true；否则返回false。 |
| count | 返回值在范围内出现的次数。示例：`number = count(iter1, iter2, value);` 在此语句中，iter1和iter2定义容器内的一组元素范围。（iter1指向范围内的第一个元素，iter2指向范围内最后一个元素之后的位置。）该语句返回值在元素范围内出现的次数。 |
| for_each | 为容器中的每个元素执行一个函数。示例：`for_each(iter1, iter2, func);` 在此语句中，iter1和iter2定义容器内的一组元素范围。（iter1指向范围内的第一个元素，iter2指向范围内最后一个元素之后的位置。）第三个参数func是函数名。该语句为范围中的每个元素调用函数func，并将元素作为参数传递。 |
| find | 查找容器中与值匹配的第一个对象，并返回指向它的迭代器。示例：`iter3 = find(iter1, iter2, value);` 在此语句中，iter1和iter2定义容器内的一组元素范围。（iter1指向范围内的第一个元素，iter2指向范围内最后一个元素之后的位置。）该语句在元素范围中搜索value。如果找到了value，函数返回指向包含该值的元素的迭代器；否则，返回迭代器iter2。 |

## 表 16-5 STL 算法（续）

| 算法 | 描述 |
| :--- | :--- |
| max_element | 返回指向范围内最大对象的迭代器。示例：iter3 = max_element(iter1, iter2); 在此语句中，iter1和iter2定义容器内的一组元素范围。（iter1指向范围内的第一个元素，iter2指向范围内最后一个元素之后的位置。）该语句返回指向范围内包含最大值的元素的迭代器。 |
| min_element | 返回指向范围内最小对象的迭代器。示例：iter3 = min_element(iter1, iter2); 在此语句中，iter1和iter2定义容器内的一组元素范围。（iter1指向范围内的第一个元素，iter2指向范围内最后一个元素之后的位置。）该语句返回指向范围内包含最小值的元素的迭代器。 |
| random_shuffle | 随机重排容器中的元素。示例：random_shuffle(iter1, iter2); 在此语句中，iter1和iter2定义容器内的一组元素范围。（iter1指向范围内的第一个元素，iter2指向范围内最后一个元素之后的位置。）该语句随机重新排序范围中的元素。 |
| sort | 对一组元素进行排序。示例：sort(iter1, iter2); 在此语句中，iter1和iter2定义容器内的一组元素范围。（iter1指向范围内的第一个元素，iter2指向范围内最后一个元素之后的位置。）该语句按升序对范围中的元素进行排序。 |

注意：STL算法需要包含algorithm头文件。

程序16-14演示了random_shuffle、sort和binary_search算法模板的使用。

```
Program 16-14

1 // This program provides a simple demonstration of the
2 // STL algorithms.
3
4 #include <iostream>
5 #include <vector> // Include the vector header
6 #include <algorithm> // Required for STL algorithms
7 using namespace std;
```

