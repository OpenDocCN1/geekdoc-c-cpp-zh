

## deque

deque（*双端队列*的缩写）几乎与 *向量* 相同，但使用频率远低于后者。它定义在 `<deque>` 头文件中。主要区别如下：

- 元素在内存中不是连续存储的。
- deque 支持在头部和尾部对元素进行真正的常数时间插入和删除（*向量*仅在尾部支持摊销常数时间）。
- deque 提供 `push_front()`、`pop_front()` 和 `emplace_front()`，而 *向量* 省略了这些方法。自 C++17 起，`emplace_front()` 返回对插入元素的引用，而不是 void。
- deque 在头部或尾部插入元素时不会使迭代器失效。
- deque 不会通过 `reserve()` 或 `capacity()` 暴露其内存管理方案。

与 *向量* 相比，deque 很少使用，因此不再进一步讨论。有关所有受支持方法的详细列表，请查阅标准库参考。

## list

标准库 *列表* 类模板，定义在 `<list>` 头文件中，是一个标准的双向链表。它支持在列表中任何位置对元素进行常数时间插入和删除，但对单个元素的访问速度较慢（线性时间）。事实上，列表甚至不提供像 `operator[]` 这样的随机访问操作。只有通过迭代器才能访问单个元素。

*列表* 的大多数操作与 *向量* 相同，包括构造函数、析构函数、复制操作、赋值操作和比较操作。本节重点介绍与 *向量* 不同的方法。

### 访问元素

*列表* 提供的访问元素的唯一方法是 `front()` 和 `back()`，两者均在常数时间内运行。这些方法返回对 *列表* 中第一个和最后一个元素的引用。所有其他元素访问必须通过迭代器执行。

*列表* 支持 `begin()`，返回指向 *列表* 中第一个元素的迭代器，以及 `end()`，返回指向 *列表* 中最后一个元素之后位置的迭代器。它还支持 `cbegin()`、`cend()`、`rbegin()`、`rend()`、`crbegin()` 和 `crend()`，与 *向量* 类似。

> 警告 *列表不提供对元素的随机访问。*

### 迭代器

*列表* 迭代器是双向的，不像 *向量* 迭代器那样是随机访问。这意味着你不能对 *列表* 迭代器进行相互加减，或对它们执行其他指针运算。

例如，如果 p 是一个列表迭代器，你可以通过 ++p 或 --p 遍历列表中的元素，但不能使用加法或减法运算符；p+n 和 p-n 不起作用。

### 添加和删除元素

列表支持与向量相同的添加元素和删除元素方法，包括 push_back()、pop_back()、emplace()、emplace_back()、insert() 的五种形式、erase() 的两种形式和 clear()。与 deque 类似，它还提供 push_front()、emplace_front() 和 pop_front()。所有这些方法（clear() 除外）在找到正确位置后均在常数时间内运行。因此，列表可能适合于对数据结构执行大量插入和删除操作，但不需要快速基于索引的元素访问的应用程序。即便如此，向量可能仍然更快。请使用性能分析器来确保。

### 列表大小

与 deque 类似，与向量不同，列表不公开其底层内存模型。因此，它们支持 size()、empty() 和 resize()，但不支持 reserve() 或 capacity()。请注意，列表上的 size() 方法具有常数复杂度，而 forward_list（稍后讨论）上的 size() 方法则不是这样。

### 特殊列表操作

列表提供了几种利用其快速元素插入和删除的特殊操作。本节提供概述和示例。有关所有方法的详尽参考，请查阅标准库参考。

### 拼接

列表的链表特性允许它在常数时间内将整个列表拼接（或插入）到另一个列表的任何位置。此方法的最简单版本如下：

```cpp
// Store the a words in the main dictionary.
list<string> dictionary{ "aardvark", "ambulance" };
// Store the b words.
list<string> bWords{ "bathos", "balderdash" };
// Add the c words to the main dictionary.
dictionary.push_back( "canticle" );
dictionary.push_back( "consumerism" );
// Splice the b words into the main dictionary.
if ( bWords.empty() ) { // nothing to do
    // an empty list has no end to the last b word.
    // so iteratorB == --cend( bWords );
}
// Iterate up to the spot where we want to insert b words.
auto it = cbegin( dictionary );
for ( ; it != cend( dictionary ); ++it ) {
    if ( *it > *iterLastB ) {
        break;
    }
}
// Add in the b words. This action removes the elements from bWords.
dictionary.splice( it, bWords );
}
```

```cpp
// Print out the dictionary.
for (const auto& word : dictionary) {
    cout << word << endl;
}
```

运行此程序的结果如下：

- aardvark
- ambulance
- bathos
- balderdash
- canticle
- consumerism

splice() 还有另外两种形式：一种是从另一个列表插入单个元素，另一种是从另一个列表插入一个范围。此外，splice() 的所有形式都可以使用源列表的普通引用或右值引用。

> 警告 拼接对作为参数传递的列表具有破坏性；它将拼接的元素从一个列表中删除，以便将其插入到另一个列表中。

### 更高效的算法版本

除了 splice()，列表还提供了几种通用标准库算法的特殊实现。通用形式在第 18 章中介绍。此处仅讨论列表提供的特定版本。

> 注意 当有选择时，应使用列表特定的方法而不是通用标准库算法，因为前者效率更高。有时你没有选择，必须使用列表特定的方法；例如，通用 std::sort() 算法需要 RandomAccessIterators，而列表不提供。

下表总结了列表作为方法提供特殊实现的算法。有关算法的更多详细信息，请参见第 18 章。

| 方法 | 描述 |
|---|---|
| remove() | 从列表中删除某些元素。 |
| remove_if() | |
| unique() | 根据 operator== 或用户提供的二元谓词，删除列表中重复的连续元素。 |
| merge() | 合并两个列表。两个列表在开始时都必须根据 operator< 或用户定义的比较器已排序。与 splice() 类似，merge() 对作为参数传递的列表具有破坏性。 |
| `sort()` | 对列表中的元素执行稳定排序。 |
| `reverse()` | 反转列表中元素的顺序。 |

### 列表示例：确定注册情况

假设你正在为大学编写计算机注册系统。你可能提供的一项功能是，从每个班级的学生列表生成大学中所有注册学生的完整列表。为了本示例起见，假设你只需编写一个函数，该函数接受一个包含学生姓名（字符串）列表的向量，加上一个因未支付学费而被退课的学生列表。此方法应生成所有课程中所有学生的完整列表，没有任何重复，且不包括已被退课的学生。请注意，学生可能参加多门课程。

以下是此方法的代码，附有解释代码的注释。借助标准库列表的强大功能，此方法实际上比其书面描述还要短！请注意，标准库允许你“嵌套”容器：在此示例中，你可以使用列表的向量。

```cpp
// courseStudents is a vector of lists, one for each course. The lists
// contain the students enrolled in those courses. They are not sorted.
// droppedStudents is a list of students who failed to pay their
// tuition and so were dropped from their courses.
//
// The function returns a list of every enrolled (non-dropped) student in
// all the courses.
list<string> getTotalEnrollment(const vector<list<string>>& courseStudents,
                                const list<string>& droppedStudents)
{
    list<string> allStudents;

    // Concatenate all the course lists onto the master list
    for (auto& lst : courseStudents) {
        allStudents.insert(cend(allStudents), cbegin(lst), cend(lst));
    }

    // Sort the master list
    allStudents.sort();

    // Remove duplicate student names (those who are in multiple courses).
    allStudents.unique();

    // Remove students who are on the dropped list.
    // Iterate through the dropped list, calling remove on the
    // master str for each student in the dropped list.
    for (auto& str : droppedStudents) {
        allStudents.remove(str);
    }

    // done!
    return allStudents;
}
```

