

```cpp
while (true) {
    int num;
    cout << "Enter a number to insert (0 to quit): ";
    cin >> num;
    if (num == 0) {
        break;
    }

    auto iter = lower_bound(begin(vec), end(vec), num);
    vec.insert(iter, num);

    cout << "New vector: ";
    for (const auto& i : vec) { cout << i << " "; }
    cout << endl;
}
```

binary_search() 算法在对数时间而非线性时间内查找匹配元素。它需要一个起始迭代器和结束迭代器来指定搜索范围、一个要搜索的值，以及可选的比较回调。如果在指定范围内找到该值，则返回 true，否则返回 false。以下示例演示了此算法：

```cpp
vector<int> vec;
populateContainer(vec);

// Sort the container
sort(begin(vec), end(vec));

while (true) {
    int num;
    cout << "Enter a number to find (0 to quit): ";
    cin >> num;
    if (num == 0) {
        break;
    }

    if (binary_search(cbegin(vec), cend(vec), num)) {
        cout << "That number is in the vector." << endl;
    } else {
        cout << "That number is not in the vector." << endl;
    }
}
```

## 集合算法

集合算法适用于任何已排序范围。includes() 算法实现标准子集判定，检查一个已排序范围的所有元素是否包含在另一个已排序范围中，顺序可以任意。

set_union()、set_intersection()、set_difference() 和 set_symmetric_difference() 算法实现这些操作的标准语义。在集合论中，并集的结果是任一集合中的所有元素。交集的结果是同时在两个集合中的所有元素。差集的结果是第一个集合中但不在第二个集合中的所有元素。对称差集的结果是集合的“异或”：即在一个集合中但不在两个集合中都存在的所有元素。

> 警告 请确保结果范围足够大，能够容纳操作结果。对于 set_union() 和 set_symmetric_difference()，结果最多为两个输入范围大小之和。对于 set_intersection()，结果最多为两个输入范围的最小大小；对于 set_difference()，结果最多为第一个范围的大小。

> 警告 不能使用关联容器（包括 set）的迭代器范围来存储结果，因为它们不允许更改键值。

以下是使用这些算法的示例：

```cpp
vector<int> vec1, vec2, result;
cout << "Enter elements for set 1: " << endl;
populateContainer(vec1);
cout << "Enter elements for set 2: " << endl;
populateContainer(vec2);

// set algorithms work on sorted ranges
sort(begin(vec1), end(vec1));
sort(begin(vec2), end(vec2));

DumpRange("Set 1: ", cbegin(vec1), cend(vec1));
DumpRange("Set 2: ", cbegin(vec2), cend(vec2));

if (includes(cbegin(vec1), cend(vec1), cbegin(vec2), cend(vec2))) {
    cout << "The second set is a subset of the first." << endl;
}
if (includes(cbegin(vec2), cend(vec2), cbegin(vec1), cend(vec1))) {
    cout << "The first set is a subset of the second" << endl;
}

result.resize(size(vec1) + size(vec2));
auto newEnd = set_union(cbegin(vec1), cend(vec1), cbegin(vec2),
    cend(vec2), begin(result));
DumpRange("The union is: ", begin(result), newEnd);

newEnd = set_intersection(cbegin(vec1), cend(vec1), cbegin(vec2),
    cend(vec2), begin(result));
DumpRange("The intersection is: ", begin(result), newEnd);

newEnd = set_difference(cbegin(vec1), cend(vec1), cbegin(vec2),
    cend(vec2), begin(result));
DumpRange("The difference between set 1 and 2 is: ", begin(result), newEnd);

newEnd = set_symmetric_difference(cbegin(vec1), cend(vec1),
    cbegin(vec2), cend(vec2), begin(result));
DumpRange("The symmetric difference is: ", begin(result), newEnd);
```

DumpRange() 是一个小型辅助函数模板，用于将给定范围的元素写入标准输出流；其实现如下：

```cpp
template<typename Iterator>
void DumpRange(string_view message, Iterator begin, Iterator end)
{
    cout << message;
    for_each(begin, end, [](const auto& element) { cout << element << " "; });
    cout << endl;
}
```

以下是程序的示例运行：

```
Enter elements for set 1:
Enter a number (0 to quit): 5
Enter a number (0 to quit): 6
Enter a number (0 to quit): 7
Enter a number (0 to quit): 8
Enter a number (0 to quit): 0
Enter elements for set 2:
Enter a number (0 to quit): 8
Enter a number (0 to quit): 9
Enter a number (0 to quit): 10
Enter a number (0 to quit): 0
Set 1: 5 6 7 8
Set 2: 8 9 10
The union is: 5 6 7 8 9 10
The intersection is: 8
The difference between set 1 and set 2 is: 5 6 7
The symmetric difference is: 5 6 7 9 10
```

merge() 算法允许将两个已排序范围合并在一起，同时保持排序顺序。结果是一个包含两个源范围所有元素的已排序范围。它以线性时间工作。所需参数如下：

- 第一个源范围的起始迭代器和结束迭代器
- 第二个源范围的起始迭代器和结束迭代器
- 目标范围的起始迭代器
- 可选：比较回调

没有 merge()，你仍然可以通过连接两个范围并对结果应用 sort() 来实现相同的效果，但这效率较低，为 O(N log N)，而非 merge() 的线性复杂度。

> 警告 始终确保提供足够大的目标范围来存储合并结果！

以下示例演示了 merge()：

```cpp
vector<int> vectorOne, vectorTwo, vectorMerged;
cout << "Enter values for first vector: " << endl;
populateContainer(vectorOne);
cout << "Enter values for second vector: " << endl;
populateContainer(vectorTwo);

// Sort both containers
sort(begin(vectorOne), end(vectorOne));
sort(begin(vectorTwo), end(vectorTwo));

// Make sure the destination vector is large enough to hold the values
// from both source vectors.
vectorMerged.resize(size(vectorOne) + size(vectorTwo));

merge(cbegin(vectorOne), cend(vectorOne),
      cbegin(vectorTwo), cend(vectorTwo),
      begin(vectorMerged));

DumpRange("Merged vector: ", cbegin(vectorMerged), cend(vectorMerged));
```

## 最小值/最大值算法

min() 和 max() 算法使用 operator< 或用户提供的二元谓词来比较两个或多个任意类型的元素，分别返回最小或最大元素的 const 引用。minmax() 算法返回一个包含两个或多个元素的最小值和最大值的 pair。这些算法不接受迭代器参数。还有 min_element()、max_element() 和 minmax_element() 可用于迭代器范围。

以下程序给出了一些示例：

```cpp
int x = 4, y = 5;
cout << "x is " << x << " and y is " << y << endl;
cout << "Max is " << max(x, y) << endl;
cout << "Min is " << min(x, y) << endl;

// Using max() and min() on more than two values
int x1 = 2, x2 = 9, x3 = 3, x4 = 12;
cout << "Max of 4 elements is " << max({ x1, x2, x3, x4 }) << endl;
cout << "Min of 4 elements is " << min({ x1, x2, x3, x4 }) << endl;

// Using minmax()
auto p2 = minmax({ x1, x2, x3, x4 });
cout << "Minmax of 4 elements is <"
     << p2.first << ", " << p2.second << ">" << endl;

// Using minmax() + C++17 structured bindings
auto [min1, max1] = minmax({ x1, x2, x3, x4 });
cout << "Minmax of 4 elements is <"
     << min1 << ", " << max1 << ">" << endl;

// Using minmax_element() + C++17 structured bindings
vector<int> vec{ 11, 33, 22 };
auto [min2, max2] = minmax_element(cbegin(vec), cend(vec));
cout << "minmax_element() result: <" << *min2 << ", " << *max2 << ">" << endl;
```

以下是程序输出：

```
x is 4 and y is 5
Max is 5
Min is 4
Max of 4 elements is 12
Min of 4 elements is 2
Minmax of 4 elements is <2,12>
Minmax of 4 elements is <2,12>
minmax_element() result: <11,33>
```

> 注意。有时你可能会遇到用于查找最小值和最大值的非标准宏。例如，GNU C 库（glibc）有 MIN() 和 MAX() 宏，而 Windows.h 头文件定义了 min() 和 max() 宏。由于这些是宏，它们可能会对其中一个参数求值两次，而 std::min() 和 std::max() 则会对每个参数求值恰好一次。请确保始终使用 C++ 版本，即 std::min() 和 std::max()。
>
> 当你想要使用 std::min() 和 std::max() 时，这些 min() 和 max() 宏也可能会干扰。在这种情况下，可以通过使用额外的一组括号来防止使用宏，如下所示：
>
> auto maxValue = (std::max)(1, 2);
>
> 在 Windows 上，你还可以通过在包含 Windows.h 之前添加 #define NOMINMAX 来防止 Windows 的 min() 和 max() 宏。

std::clamp() 是 <algorithm> 中定义的一个小型辅助函数，可用于确保某个值（v）介于给定的最小值（lo）和最大值（hi）之间。如果 v < lo，则返回 lo 的引用；如果 v > hi，则返回 hi 的引用；否则返回 v 的引用。以下是一个示例：

```cpp
cout << clamp(-3, 1, 10) << endl;
cout << clamp(3, 1, 10) << endl;
cout << clamp(22, 1, 10) << endl;
```

输出如下：

```
1
3
10
```

