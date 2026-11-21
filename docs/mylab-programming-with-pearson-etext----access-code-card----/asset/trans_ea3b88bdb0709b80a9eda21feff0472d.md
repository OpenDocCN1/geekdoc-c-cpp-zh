

```
30 // find 20 in intMultiset; find returns iterator
31 result = intMultiset.find( 20 );
32
33 if ( result == intMultiset.end() ) // will be true hence
34 cout << "Did not find value 20\n"; // did not find 20
35
36 // insert elements of array a into intMultiset
37 intMultiset.insert( a.begin(), a.end() );
38
39 cout << "\nAfter insert, intMultiset contains:\n";
40 copy( intMultiset.begin(), intMultiset.end(),
41 ostream_iterator< int >( cout, " " ) );
42
43 // determine lower and upper bound of 22 in intMultiset
44 cout << "\n\nLower bound of 22: "
45 << *( intMultiset.lower_bound( 22 ) );
46 cout << "\nUpper bound of 22: "
47 << *( intMultiset.upper_bound( 22 ) );
48
49 // use equal_range to determine lower and upper bound
50 // of 22 in intMultiset
51 auto p = intMultiset.equal_range( 22 );
52
53 cout << "\n\nEqual range of 22: " << "\n Lower bound: "
54 << *( p.first ) << "\n Upper bound: " << *( p.second );
55 } // end main
```

目前多重集中有 0 个值为 15 的元素
插入后，多重集中有 2 个值为 15 的元素

找到值 15
未找到值 20

插入后，intMultiset 包含：
1 7 9 13 15 15 18 22 22 30 85 100

22 的下界：22
22 的上界：30

22 的 equal_range：
下界：22
上界：30

## 图 15.15 | 标准库 multiset 类模板。（第 2 部分，共 2 部分）

## 创建多重集

第 14 行创建一个按升序排列的 int 多重集，使用函数对象 `less<int>`。升序是多重集的默认顺序，因此可以省略 `less<int>`。

C++11 修复了一个编译器问题，该问题涉及 `less<int>` 的右尖括号 `>` 与多重集类型的右尖括号 `>` 之间的间距。在 C++11 之前，如果将此多重集的类型指定为 `multiset<int, less<int>> intMultiset;`，编译器会将类型末尾的 `>>` 视为 `>>` 运算符并生成编译错误。出于此原因，您必须在 `set<int>` 的右尖括号 `>` 与多重集类型的右尖括号 `>`（或任何其他类似模板类型，例如 `vector<vector<int>>`）之间插入一个空格。从 C++11 开始，上述声明可以正确编译。

## **multiset 成员函数 count**

第 17 行使用函数 `count`（所有关联容器均可用）来统计当前多重集中值 15 出现的次数。

## **multiset 成员函数 insert**

第 20–21 行使用函数 `insert` 的几个重载版本中的一个，将值 15 两次添加到多重集中。`insert` 的第二个版本接受一个迭代器和一个值作为参数，并从指定的迭代器位置开始查找插入点。`insert` 的第三个版本接受两个迭代器作为参数，用于指定要从另一个容器添加到多重集的值范围。

## **multiset 成员函数 find**

第 26 行使用函数 `find`（所有关联容器均可用）来定位多重集中的值 15。函数 `find` 返回一个迭代器或 const 迭代器，指向找到值的位置。如果未找到该值，`find` 返回一个与在容器上调用 `end` 所返回的值相等的迭代器或 const 迭代器。第 32 行演示了这种情况。

## **将另一个容器的元素插入多重集**

第 38 行使用函数 `insert` 将数组 `a` 的元素插入多重集。在第 40 行，`copy` 算法按升序将多重集的元素复制到标准输出。

## **multiset 成员函数 lower_bound 和 upper_bound**

第 44 和 45 行使用函数 `lower_bound` 和 `upper_bound`（所有关联容器均可用）来定位多重集中值 22 的最早出现位置以及值 22 最后一次出现后的元素。这两个函数都返回迭代器或 const 迭代器，指向适当位置；如果值不在多重集中，则返回 `end` 返回的迭代器。

## **pair 对象和 multiset 成员函数 equal_range**

第 49 行创建并初始化一个名为 `p` 的 `pair` 对象。再次，我们使用 C++11 的 `auto` 关键字从其初始值推断变量的类型——在此例中，即多重集成员函数 `equal_range` 的返回值，它是一个 `pair` 对象。此类对象关联值对。`p` 的内容将是我们 int 多重集的两个 const 迭代器。多重集函数 `equal_range` 返回一个 `pair`，包含调用 `lower_bound` 和 `upper_bound` 的结果。`pair` 类型包含两个名为 `first` 和 `second` 的公共数据成员。第 49 行使用函数 `equal_range` 来确定多重集中 22 的 `lower_bound` 和 `upper_bound`。第 52 行使用 `p.first` 和 `p.second` 访问 `lower_bound` 和 `upper_bound`。我们解引用了迭代器以输出 `equal_range` 返回的位置处的值。虽然我们在此未这样做，但您应始终确保在解引用迭代器之前，`lower_bound`、`upper_bound` 和 `equal_range` 返回的迭代器不等于容器的 `end` 迭代器。

## C++11：可变参数类模板 tuple

C++ 还包含类模板 `tuple`，它类似于 `pair`，但可以容纳任意数量的各种类型的项目。从 C++11 开始，类模板 `tuple` 已使用可变参数模板重新实现——可变参数模板是可以接收可变数量参数的模板。我们在第 24 章“C++11：其他功能”中讨论 `tuple` 和可变参数模板。

## 15.6.2 set 关联容器

set 关联容器（来自头文件 `<set>`）用于快速存储和检索唯一键。set 的实现与 multiset 相同，区别在于 set 必须具有唯一键。因此，如果尝试将重复键插入 set，则该重复键会被忽略；因为这是 set 的预期数学行为，我们不将其视为常见编程错误。set 支持双向迭代器（但不支持随机访问迭代器）。如果键的顺序不重要，可以改用 `unordered_set`（头文件 `<unordered_set>`）。图 15.16 演示了一个 double 的 set。

```
// Fig. 15.16: fig15_16.cpp
// Standard Library set class template.
#include <iostream>
#include <array>
#include <set>
#include <algorithm>
#include <iterator> // ostream_iterator
using namespace std;

int main()
{
   const size_t SIZE = 5;
   array< double, SIZE > a = { 2.1, 4.2, 9.5, 2.1, 3.7 };
   set< double, less< double > > doubleSet( a.begin(), a.end() );
   ostream_iterator< double > output( cout, " " );

   cout << "doubleSet contains: ";
   copy( doubleSet.begin(), doubleSet.end(), output );

   // insert 13.8 in doubleSet; insert returns pair in which
   // p.first represents location of 13.8 in doubleSet and
   // p.second represents whether 13.8 was inserted
   auto p = doubleSet.insert( 13.8 ); // value not in set
   cout << "\n" << *p.first << " was " << ( p.second ? "inserted" :
      "already in doubleSet" ) << "\n";
   cout << "doubleSet contains: ";
   copy( doubleSet.begin(), doubleSet.end(), output );
   copy( doubleSet.begin(), doubleSet.end(), output );
   cout << endl;
   // end main;
}
```

doubleSet 包含：2.1 3.7 4.2 9.5
已插入 13.8
doubleSet 包含：2.1 3.7 4.2 9.5 13.8
未插入 9.5
doubleSet 包含：2.1 3.7 4.2 9.5 13.8

## 图 15.16 标准库 set 类模板。（第 2 部分，共 2 部分）

第 14 行使用函数对象 `less<double>` 创建一个按升序排列的 double set。构造函数调用获取数组 `a` 中的所有元素并将其插入 set。第 18 行使用算法 `copy` 输出 set 的内容。请注意，值 2.1——在数组 `a` 中出现了两次——在 `doubleSet` 中只出现一次。这是因为容器 set 不允许重复项。

第 23 行定义并初始化一个 `pair` 以存储对 set 函数 `insert` 的调用结果。返回的 `pair` 包含一个指向 set 中插入项的 `const_iterator` 和一个 `bool` 值，指示是否插入了该项——如果该项不在 set 中则为 true；如果已存在则为 false。

第 23 行使用函数 `insert` 将值 13.8 放入 set。返回的 `pair` `p` 包含一个指向 set 中值 13.8 的迭代器 `p.first` 和一个 `bool` 值，该值为 true，因为已插入该值。第 30 行尝试插入 9.5，该值已在 set 中。输出显示 9.5 未再次插入，因为 set 不允许重复键。在此情况下，返回的 `pair` 中的 `p.first` 指向 set 中现有的 9.5。

## 15.6.3 multimap 关联容器

multimap 关联容器用于快速存储和检索键及其关联值（通常称为键值对）。许多与多重集和 set 一起使用的函数也用于 multimap 和 map。multimap 和 map 的元素是键值对，而不是单个值。在向 multimap 或 map 插入时，使用包含键和值的 `pair` 对象。键的顺序由比较器函数对象确定。例如，在使用整数作为键类型的 multimap 中，可以使用比较器函数对象 `less<int>` 将键按升序排序。multimap 允许重复键，因此多个值可以关联到单个键。这称为一对多关系。例如，在信用卡交易处理系统中，一个信用卡账户可以有多个关联交易；在大学中，一个学生可以选修多门课程，一名教授可以教许多学生；在军队中，一个军衔（如“士兵”）有许多人。multimap 支持双向迭代器，但不支持随机访问迭代器。图 15.17 演示了 multimap 关联容器。必须包含头文件 `<map>` 才能使用类 multimap。如果键的顺序不重要，可以改用 `unordered_multimap`（头文件 `<unordered_map>`）。

