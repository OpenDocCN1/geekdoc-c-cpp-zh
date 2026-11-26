

## 输入

```cpp
// sum elements from two vectors and store result in a deque
transform(numsInVec1.cbegin(), // start of source range 1
          numsInVec1.cend(),   // end of source range 1
          numsInVec2.cbegin(), // start of source range 2
          sumInDeque.begin(),  // store result in a deque
          plus<int>());        // binary function plus
```

`transform()` 的两个版本始终会将指定转换函数的结果分配到提供的目标范围，这与 `for_each()` 不同，后者仅作用于单个范围。`std::transform()` 的用法在清单 23.7 中演示。

## 清单 23.7 将 std::transform() 与一元函数和二元函数一起使用

```cpp
0: #include <algorithm>
1: #include <string>
2: #include <vector>
3: #include <deque>
4: #include <iostream>
5: #include <functional>
6:
7: int main()
8: {
9:     using namespace std;
10:
11:     string str("THIS is a TEst string!");
12:     cout << "The sample string is: " << str << endl;
13:
14:     string strLowerCaseCopy;
15:     strLowerCaseCopy.resize(str.size());
16:
17:     transform(str.cbegin(), // start source range
18:               str.cend(),   // end source range
19:               strLowerCaseCopy.begin(), // start destination range
20:               ::tolower);   // unary function
21:
22:     cout << "\nResult of 'transform' on the string with 'tolower':\n";
23:     cout << "\"" << strLowerCaseCopy << "\"" << endl << endl;
24:
25:     // Two sample vectors of integers...
26:     vector<int> numsInVec1{ 2017, 0, -1, 42, 10101, 25 };
27:     vector<int> numsInVec2(numsInVec1.size(), -1);
28:
29:     // A destination range for holding the result of addition
30:     deque<int> sumInDeque(numsInVec1.size());
31:     transform(numsInVec1.cbegin(), // start of source range 1
32:               numsInVec1.cend(),   // end of source range 1
33:               numsInVec2.cbegin(), // start of source range 2
34:               sumInDeque.begin(),  // start of destination range
35:              plus<int>());         // binary function
36:
37:     cout << "Result of 'transform' using binary function 'plus': \n";
38:     cout << "Index  Vector1 + Vector2 = Result (in Deque)\n";
39:     for (size_t index = 0; index < numsInVec1.size(); ++index)
40:     {
41:         cout << index << "\t" << numsInVec1[index] << "\t + " <<
42:              numsInVec2[index] << "\t = " <<
43:              sumInDeque[index] << endl;
44:     }
45:
46:     return 0;
47: }
```

## 输出

示例字符串是: THIS is a TEst string!

对字符串使用 'tolower' 的 'transform' 结果：

> "this is a test string!"

使用二元函数 'plus' 的 'transform' 结果：

| 索引 | 向量1 | 向量2 | 结果 (在 Deque 中) |
|---|---|---|---|
| 0 | 2017 | + -1 | = 2016 |
| 1 | 0 | + -1 | = -1 |
| 2 | -1 | + -1 | = -2 |
| 3 | 42 | + -1 | = 41 |
| 4 | 10101 | + -1 | = 10100 |
| 5 | 25 | + -1 | = 24 |

## 分析

此示例演示了 `std::transform()` 的两个版本：一个使用一元函数 `tolower()` 作用于单个范围（如第 20 行所示），另一个作用于两个范围并使用二元函数 `plus()`（如第 36 行所示）。第一个版本将字符串的字符逐个转换为小写。如果使用 `toupper()` 代替 `tolower()`，则可实现转换为大写。`std::transform()` 的另一个版本（如第 32 至 36 行所示）作用于从两个输入范围（在此示例中为两个向量）获取的元素，并以 STL 函数 `plus()`（由头文件 `<functional>` 提供）形式的二元谓词将它们相加。`std::transform()` 每次取一对元素，将其提供给二元函数 `plus`，并将结果分配给目标范围中的一个元素——该元素恰好属于 `std::deque` 容器。请注意，用于保存结果的容器的更改纯粹是为了演示目的，以展示迭代器可以多好地将容器及其实现与 STL 算法抽象开来。`transform()` 是一种算法，它处理范围，实际上不需要知道实现这些范围的容器的详细信息。因此，输入范围恰好位于 `vector` 中，输出范围恰好位于 `deque` 中，一切运行良好——只要定义范围的边界（作为 `transform` 的输入参数提供）是有效的。

## 复制和删除操作

STL 提供三个突出的复制函数：`copy()`、`copy_if()` 和 `copy_backward()`。`copy()` 以正向方向将源范围的内容分配给目标范围：

```cpp
auto lastElement = copy(numsInList.cbegin(), // start source range
                        numsInList.cend(),   // end source range
                        numsInVec.begin());  // start dest range
```

`copy_if()` 在你提供的一元谓词返回 `true` 时复制元素：

```cpp
// copy odd numbers from list into vector
copy_if(numsInList.cbegin(), numsInList.cend(),
        lastElement, // copy position in dest range
        [](int element) { return ((element % 2) == 1); });
```

`copy_backward()` 以反向方向将内容分配给目标范围：

```cpp
copy_backward(numsInList.cbegin(),
              numsInList.cend(),
              numsInVec.end());
```

另一方面，`remove()` 删除容器中与指定值匹配的元素：

```cpp
// Remove all instances of '0', resize vector using erase()
auto newEnd = remove(numsInVec.begin(), numsInVec.end(), 0);
numsInVec.erase(newEnd, numsInVec.end());
```

`remove_if()` 使用一元谓词，并删除容器中谓词求值为 `true` 的元素：

```cpp
// Remove all odd numbers from the vector using remove_if
newEnd = remove_if(numsInVec.begin(), numsInVec.end(),
                   [](int num) { return ((num % 2) == 1); }); //predicate
numsInVec.erase(newEnd, numsInVec.end()); // resizing
```

清单 23.8 演示了复制和删除函数的用法。

## 输入

## 清单 23.8 使用 copy()、copy_if()、remove() 和 remove_if() 将列表复制到向量中并删除零和偶数

```cpp
0: #include <algorithm>
1: #include <vector>
2: #include <list>
3: #include <iostream>
4: using namespace std;
5:
6: template <typename T>
7: void DisplayContents(const T& container)
8: {
9:    for_each(container.begin(), container.end(),
10:      [](const auto& element) {cout << element << ' '; });
11:
12:   cout << "\n Number of elements: " << container.size() << endl;
13: }
14:
15: int main()
16: {
17:   list<int> numsInList{ 2017, 0, -1, 42, 10101, 25 };
18:
19:   cout << "Source(list) contains:" << endl;
20:   DisplayContents(numsInList);
21:
22:   // Initialize vector to hold 2x elements as the list
23:   vector<int> numsInVec(numsInList.size() * 2);
24:
25:   auto lastElement = copy(numsInList.cbegin(), // start source range
26:                             numsInList.cend(), // end source range
27:                             numsInVec.begin()); // start dest range
28:
29:   // copy odd numbers from list into vector
30:   copy_if(numsInList.cbegin(), numsInList.cend(),
31:           lastElement,
32:           [](int element){return((element % 2) != 0);});
33:
34:   cout << "Destination(vector) after copy and copy_if:\n";
35:   DisplayContents(numsInVec);
36:
37:   // Remove all instances of '0', resize vector using erase()
38:   auto newEnd = remove(numsInVec.begin(), numsInVec.end(), 0);
39:   numsInVec.erase(newEnd, numsInVec.end());
40:
41:   // Remove all odd numbers from the vector using remove_if
42:   newEnd = remove_if(numsInVec.begin(), numsInVec.end(),
43:     [](int element) {return((element % 2) != 0);});
44:     numsInVec.erase(newEnd, numsInVec.end()); // resizing
45:
46:     cout << "Destination(vector) after remove, remove_if, erase:\n";
47:     DisplayContents(numsInVec);
48:
49:     return 0;
50: }
```

## 输出

源(列表)包含：
2017 0 -1 42 10101 25 | 元素数量：6
复制和 copy_if 后的目标(向量)：
2017 0 -1 42 10101 25 -1 2017 -1 10101 25 0 0 | 元素数量：12
删除、remove_if 和 erase 后的目标(向量)：
42 | 元素数量：1

## 分析

`copy()` 的用法在第 25 行演示，它将列表的内容复制到向量中。`copy_if()` 在第 30 行使用，并将源范围 `numsInList` 中的所有奇数复制到目标范围 `numsInVec` 中，起始位置为 `copy()` 返回的迭代器位置 `lastElement`。第 38 行的 `remove()` 从 `numsInVec` 中删除所有 0 的实例。第 42 行的 `remove_if()` 删除所有奇数。

## 注意

> 清单 23.8 中的 `DisplayContainer<>` 函数版本与清单 23.3 中的版本不同，因为它使用了 `for_each()` 和 lambda 表达式。

## 警告

> 清单 23.8 演示了 `remove()` 和 `remove_if()` 都返回指向容器新末尾的迭代器。但是，容器 `numsInVec` 尚未调整大小。元素已被删除算法删除，其他元素已向前移动，但大小保持不变，这意味着向量末尾存在值。要调整容器大小（这一点很重要；否则，末尾会有不需要的值），您需要在后续调用 `erase()` 时使用 `remove()` 或 `remove_if()` 返回的迭代器，如第 39 行和第 44 行所示。

