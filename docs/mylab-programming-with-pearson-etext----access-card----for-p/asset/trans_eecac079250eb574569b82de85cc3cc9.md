

（这是一个成员函数）从原始 vector 中删除不及格学生的记录。以这种方式编写程序。

- b. 考虑此解决方案的效率。你可能正在从 vector 中间删除 O(N) 个成员。在这种情况下，你需要移动大量成员。从 vector 中间执行 erase 是一个 O(N) 操作。给出该程序运行时间的 big-O 估计。

- c. 如果你使用了 list<StudentInfo>，erase 和 insert 函数的运行时间分别是多少？考虑 list 的 erase 时间效率如何影响程序的运行时间。使用 list 而不是 vector 重写此程序。请记住，list 不提供索引或随机访问，且其迭代器仅为双向迭代器，而非随机访问迭代器。

- 5. 重做（或第一次做）第 11 章的编程项目 9，但使用 STL set 模板类而不是你自己的 set 类。使用泛型 set_intersection 函数计算 Q 和 D 的交集。

以下是 set_intersection 的示例，用于对集合 A 与集合 B 求交集并将结果存储在 C 中，其中所有集合都是字符串集合：

```cpp
#include <iterator>
#include <set>
#include <string>
...
set<string> C;
// Note space between >> in line below
insert_iterator<set<string> > ciIterator(C, C.begin());
set_intersection(A.begin(), A.end(),
                 B.begin(), B.end(),
                 ciIterator);
// set C now contains the intersection of A and B
```

- 6. 在本项目中，你将创建一个使用 vector 存储的图书数据库。跟踪每本书的作者、标题和出版日期。你的程序应有一个主菜单，允许用户从以下选项中选择：(1) 添加书籍的作者、标题和日期；(2) 按作者排序打印图书的字母列表；以及 (3) 退出。

你必须使用一个类来存储每本书的数据。该类必须包含三个字符串字段：一个存储作者姓名，一个存储出版日期，另一个存储书籍标题。将整个图书数据库存储在一个 vector 中，其中每个 vector 元素都是一个图书类对象。

要对数据进行排序，请使用 <algorithm> 库中的泛型 sort 函数。请注意，这要求你定义 < 运算符来比较两个 Book 类型的对象，以便比较两本书的 author 字段。

输入/输出行为的示例如下。你的 I/O 不必完全相同，这只是为了让你了解功能。

- 从以下选项中选择：
- 1. 添加新书
- 2. 按作者打印排序后的列表
- 3. 退出
- 1

请输入书名：
More Than Human
请输入作者：
Sturgeon, Theodore
请输入日期：
1953

- 从以下选项中选择：
- 1. 添加新书
- 2. 按作者打印排序后的列表
- 3. 退出
- 1

请输入书名：
Problem Solving with C++
请输入作者：
Savitch, Walter
请输入日期：
2015

- 从以下选项中选择：
- 1. 添加新书
- 2. 按作者打印排序后的列表
- 3. 退出
- 2

目前为止输入的书籍，按作者字母顺序排列如下：
Savitch, Walter. Problem Solving with C++. 2015.
Sturgeon, Theodore. More Than Human. 1953.

- 从以下选项中选择：
- 1. 添加新书
- 2. 按作者打印排序后的列表
- 3. 退出
- 1

请输入书名：
At Home in the Universe
请输入作者：
Kauffman
请输入日期：
1996

- 从以下选项中选择：
- 1. 添加新书
- 2. 按作者打印排序后的列表
- 3. 退出

目前为止输入的书籍，按作者字母顺序排列如下：
Kauffman, At Home in the Universe, 1996
Savitch, Walter. Problem Solving with C++. 2015.
Sturgeon, Theodore. More Than Human. 1953.

- 7. 重做（或第一次做）第 14 章的编程项目 8，但对所有集合操作使用 STL set 类，并使用 STL 链表类来存储和操作每个单独的排列。在创建包含列表的集合时，如果你使用的编译器早于 C++11，请确保在最后两个 '>' 之间放置一个空格。例如，set<list<int> > 定义了一个集合，其元素是包含 int 类型元素的链表。没有空格的代码 set<list<int> > 会产生编译器错误。（此问题已随 C++11 的发布而解决。）

- 8. 你收集了一个电影评分文件，每部电影的评分范围是 1（差）到 5（优秀）。文件的第一行是一个数字，标识文件中有多少个评分。随后的每个评分由两行组成：电影名称，后跟 1 到 5 的数字评分。以下是包含四部独特电影和七个评分的示例评分文件：

```
7
Harry Potter and the Order of the Phoenix
4
Harry Potter and the Order of the Phoenix
5
The Bourne Ultimatum
3
Harry Potter and the Order of the Phoenix
4
The Bourne Ultimatum
4
Wall-E
4
Glitter
1
```

编写一个程序，读取此格式的文件，计算每部电影的平均评分，并输出平均分及评论数量。以下是示例数据的期望输出：
Glitter: 1 review, average of 1 / 5
Harry Potter and the Order of the Phoenix: 3 reviews, average of 4.3 / 5

The Bourne Ultimatum: 2 reviews, average of 3.5 / 5
Wall-E: 1 review, average of 4 / 5

使用 map 或多个 map 来计算输出。你的 map 应该从表示每部电影名称的字符串索引到整数，这些整数存储电影的评论数量和评分总和。

- 9. 考虑一个文本文件，其中包含从多个不同来源汇编的姓名，每行一个姓名。示例如下：

- Brooke Trout
- Dinah Soars
- Jed Dye
- Brooke Trout
- Jed Dye
- Paige Turner

文件中存在重复姓名。我们希望生成一个邀请名单，但不想向同一个人发送多份邀请。编写一个程序，使用 set 模板类消除重复姓名。从文件中读取每个姓名，将其添加到 set 中，然后输出 set 中的所有姓名以生成无重复的邀请名单。

- 10. 完成第 8 章的编程项目 16，但使用 Racer 类来存储每个参赛者的信息。该类应存储参赛者的姓名、号码布号码、完赛名次，以及 RFID 传感器记录的所有分段时间。你可以选择合适的结构来存储这些信息。包括适当的函数来访问或更改参赛者的信息，以及一个构造函数。

使用 map 来存储比赛数据。map 应该使用号码布号码作为键，值应为与该号码布号码对应的 Racer 对象。使用 map 后，你不再需要搜索号码布号码。你可以直接根据号码布号码访问分段时间和最终名次。

如果你没有使用 C++11 或更高版本，请不要忘记在定义 vector 的 map 时，> > 字符之间需要一个空格。

此页故意留空

## C++ 关键字

以下关键字不得用于 C++ 语言中预定义用途以外的任何用途。特别是，不要将它们用作变量名或程序员定义的函数。除了下面列出的关键字外，包含双下划线 (__) 的标识符保留供 C++ 实现和标准库使用，不应在你的程序中使用。

| alignas | default | if | reinterpret_cast | try |
|---|---|---|---|---|
| alignof | delete | inline | return | typedef |
| asm | do | int | short | typeid |
| auto | double | long | signed | typename |
| bool | dynamic_cast | mutable | sizeof | union |
| break | else | namespace | static | unsigned |
| case | enum | new | static_assert | using |
| catch | explicit | noexcept | static_cast | virtual |
| char | export | nullptr | struct | void |
| class | extern | operator | switch | volatile |
| const | false | private | template | wchar_t |
| const_cast | float | protected | this | while |
| constexpr | for | public | thread_local | |
| continue | friend | register | throw | |
| decltype | goto | | true | |

运算符和标点符号的这些替代表示也是保留的，也不应以其他方式使用。

| and && | and_eq &= | bitand & | bitor | compl ~ | not ! |
|---|---|---|---|---|---|
| not_eq != | or || | or_eq |= | xor ^ | xor_eq ^= | |

