

min_element() 算法返回最小元素的位置。（如果有多个最小元素，算法返回第一个。）下一条语句打印迭代器所指的元素：

```
cout << "min: " << *minpos << endl;
```

当然，你也可以在一条语句中完成两者：

```
cout << *min_element(coll.cbegin(), coll.end()) << endl;
```

下一个算法 sort() 正如其名所示，对由两个参数定义的范围内的元素进行排序。和往常一样，你可以传递一个可选的排序准则。默认排序准则是 operator <。因此，在此示例中，容器的所有元素都按升序排列：

```
sort (coll.begin(), coll.end());
```

因此，之后，向量包含按以下顺序排列的元素：

```
1 2 3 4 5 6
```

请注意，这里不能使用 cbegin() 和 cend()，因为 sort() 修改元素的值，而 const_iterators 不允许这样做。

find() 算法在给定范围内查找一个值。在此示例中，该算法在整个容器中查找第一个等于值 3 的元素：

```
auto pos3 = find (coll.begin(), coll.end(), // range
                      3);                    // value
```

如果 find() 算法成功，它返回找到元素的迭代器位置。如果算法失败，它返回作为第二个参数传递的范围的末尾，这里是 coll 的尾后迭代器。在此示例中，值 3 被找到为第三个元素，因此之后，pos3 指向 coll 的第三个元素。

示例中调用的最后一个算法是 reverse()，它反转传递范围的元素。这里，由 find() 算法找到的第三个元素和尾后迭代器作为参数传递：

```
reverse (pos3, coll.end());
```

此调用反转从第三个元素到最后一个元素的顺序。因为这是一个修改操作，我们必须在这里使用非常量迭代器，这也解释了为什么我们使用 begin() 和 end() 调用 find() 而不是 cbegin() 和 cend()。否则，pos3 将是一个 const_iterator，将其传递给 reverse() 时会导致错误。

程序的输出如下：

```
min: 1
max: 6
1 2 6 5 4 3
```

请注意，此示例使用了 C++11 的一些特性。如果你的平台不支持 C++11 的所有特性，同样的程序可能如下所示：

```cpp
// stl/algo1old.cpp

#include <algorithm>
#include <vector>
#include <iostream>
using namespace std;

int main()
{
    // create vector with elements from 1 to 6 in arbitrary order
    vector<int> coll;
    coll.push_back(2);
    coll.push_back(5);
    coll.push_back(4);
    coll.push_back(1);
    coll.push_back(6);
    coll.push_back(3);

    // find and print minimum and maximum elements
    vector<int>::const_iterator minpos = min_element(coll.begin(),
                                                     coll.end());
    cout << "min: " << *minpos << endl;
    vector<int>::const_iterator maxpos = max_element(coll.begin(),
                                                     coll.end());
    cout << "max: " << *maxpos << endl;

    // sort all elements
    sort (coll.begin(), coll.end());

    // find the first element with value 3
    vector<int>::iterator pos3;
    pos3 = find (coll.begin(), coll.end(),   // range
                 3);                         // value

    // reverse the order of the found element with value 3
    // and all following elements
    reverse (pos3, coll.end());

    // print all elements
    vector<int>::const_iterator pos;
    for (pos=coll.begin(); pos!=coll.end(); ++pos) {
        cout << *pos << ' ';
    }
    cout << endl;
}
```

差异如下：

- 不能使用初始化列表来初始化向量。
- 未提供成员 `cbegin()` 和 `cend()`，因此你必须改用 `begin()` 和 `end()`。但你仍然可以使用 `const_iterators`。
- 不使用 auto，你始终必须显式声明迭代器。
- 不使用基于范围的 `for` 循环，你必须使用迭代器来输出每个元素。

## 6.4.1 范围

所有算法都处理一个或多个 *范围* 的元素。这样的范围可能包含容器的所有元素，但不一定如此。因此，为了能够处理容器元素的子集，你将范围的开头和结尾作为两个单独的参数传递，而不是将整个集合作为一个参数传递。

此接口灵活但危险。调用者必须确保第一个和第二个参数定义了一个有效范围。如果范围的结尾可以通过迭代元素从开头 *可达*，则该范围有效。这意味着程序员必须确保两个迭代器属于同一个容器，并且开头不在结尾之后。否则，行为是未定义的，可能导致无限循环或禁止的内存访问。在这方面，迭代器和普通指针一样不安全。但未定义行为也意味着 STL 的实现可以自由地发现此类错误并相应地处理它们。以下段落表明，确保范围有效并不总是听起来那么容易。有关陷阱和 STL 安全版本的更多详细信息，请参见第 6.12 节，第 245 页。

每个算法都处理 *半开* 范围。因此，范围被定义为包含用作范围开头的位置，但排除用作范围结尾的位置。这个概念通常使用半开范围的传统数学符号来描述：
`[begin,end)`
或
`[begin,end[`

在此书中，我使用第一个替代方案。

半开范围概念的优点是简单，并避免了对空集合的特殊处理（参见第 6.3 节，第 189 页）。但是，它也有一些缺点。请考虑以下示例：

```
// stl/find1.cpp

#include <algorithm>
#include <list>
#include <iostream>
using namespace std;

int main()
{
    list<int> coll;

    // insert elements from 20 to 40
    for (int i=20; i<=40; ++i) {
        coll.push_back(i);
    }
```

```
// find position of element with value 3
// - there is none, so pos3 gets coll.end()
auto pos3 = find (coll.begin(), coll.end(), // range
                      3); // value
```

```
// reverse the order of elements between found element and the end
// - because pos3 is coll.end() it reverses an empty range
reverse (pos3, coll.end());
```

```
// find positions of values 25 and 35
list<int>::iterator pos25, pos35;
pos25 = find (coll.begin(), coll.end(), // range
                  25); // value
pos35 = find (coll.begin(), coll.end(), // range
                  35); // value
```

```
// print the maximum of the corresponding range
// - note: including pos25 but excluding pos35
cout << "max: " << *max_element (pos25, pos35) << endl;
```

```
// process the elements including the last position
cout << "max: " << *max_element (pos25, ++pos35) << endl;
}
```

在此示例中，集合被初始化为 20 到 40 的整数值。当查找值为 3 的元素失败时，find() 在此示例中返回已处理范围的末尾（coll.end()）并将其赋给 pos3。将该返回值用作后续 reverse() 调用中范围的开头不会有问题，因为它会导致以下调用：

```
reverse (coll.end(), coll.end());
```

这只是一个反转空范围的调用。因此，这是一个没有效果的操作（所谓的 "no-op"）。

但是，如果使用 find() 查找子集的第一个和最后一个元素，你应该考虑将这些迭代器位置作为范围传递会排除最后一个元素。因此，max_element() 的第一个调用

```
max_element (pos25, pos35)
```

找到的是 34 而不是 35：

```
max: 34
```

要处理最后一个元素，你必须传递最后一个元素之后的位置：

```
max_element (pos25, ++pos35)
```

这样做会产生正确的结果：

```
max: 35
```

请注意，此示例使用 list 作为容器。因此，你必须使用 operator ++ 来获取 pos35 之后的位置。如果你有随机访问迭代器，如向量和双端队列，你也可以使用表达式 pos35 + 1，因为随机访问迭代器允许迭代器算术运算（有关详细信息，请参见第 6.3.2 节，第 198 页，以及第 9.2.5 节，第 438 页）。

当然，你可以使用 pos25 和 pos35 在该子范围中查找某物。同样，要包含 pos35 进行搜索，你必须传递 pos35 之后的位置。例如：

```
// increment pos35 to search with its value included
++pos35;
pos30 = find(pos25,pos35,        // range
             30);                // value
if (pos30 == pos35) {
    cout << "30 is NOT in the subrange" << endl;
}
else {
    cout << "30 is in the subrange" << endl;
}
```

本节中的所有示例之所以有效，仅仅是因为你知道 pos25 在 pos35 前面。否则，[pos25,pos35] 将不是一个有效范围。如果你不确定哪个元素在前面，事情会变得更加复杂，并且很容易发生未定义行为。

假设你不知道值为 25 的元素是否在值为 35 的元素前面。甚至可能一个或两个值都不存在。通过使用随机访问迭代器，你可以调用 operator < 来检查这一点：

```
if (pos25 < pos35) {
    // only [pos25,pos35) is valid
    ...
} else if (pos35 < pos25) {
    // only [pos35,pos25) is valid
    ...
} else {
    // both are equal, so both must be end()
    ...
}
```

但是，如果没有随机访问迭代器，你就没有简单快速的方法来找出哪个迭代器在前面。你只能在开头到另一个迭代器的范围内，或在另一个迭代器到结尾的范围内搜索一个迭代器。在这种情况下，你应该像这样更改你的算法：

