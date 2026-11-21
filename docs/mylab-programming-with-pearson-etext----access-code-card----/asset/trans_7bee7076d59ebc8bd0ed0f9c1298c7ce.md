

### 性能提示 15.11
多重映射的实现旨在高效定位与给定键配对的所有值。

```
// Fig. 15.17: fig15_17.cpp
// Standard Library multimap class template.
#include <iostream>
#include <map> // multimap class-template definition
using namespace std;

int main()
{
   multimap< int, double, less< int > > pairs; // create multimap

   cout << "There are currently " << pairs.count( 15 )
      << " pairs with key 15 in the multimap\n";

   // insert two value-type objects in pairs
   pairs.insert( make_pair( 15, 2.7 ) );
   pairs.insert( make_pair( 15, 99.3 ) );

   cout << "\nAfter inserts, there are " << pairs.count( 15 )
      << " pairs with key 15\n\n";

   // insert five value_type objects in pairs
   pairs.insert( make_pair( 30, 111.11 ) );
   pairs.insert( make_pair( 10, 22.22 ) );
   pairs.insert( make_pair( 25, 33.333 ) );
   pairs.insert( make_pair( 20, 9.345 ) );
   pairs.insert( make_pair( 5, 77.54 ) );

   cout << "Multimap pairs contains:\nKey\tValue\n";

   // walk through elements of pairs
   for ( auto mapItem : pairs )
      cout << mapItem.first << '\t' << mapItem.second << '\n';

   cout << endl;
} // end main
```

```
There are currently 0 pairs with key 15 in the multimap
After inserts, there are 2 pairs with key 15

Multimap pairs contains:
Key Value
5 77.54
10 22.22
15 2.7
15 99.3
20 9.345
25 33.333
30 111.11
```

第9行创建了一个多重映射，其中键类型为int，键关联的值类型为double，元素按升序排列。第11行使用count函数来确定键为15的键–值对的数量（目前还没有，因为容器为空）。

第15行使用insert函数向多重映射中添加一个新的键–值对。表达式make_pair(15, 2.7)创建一个pair对象，其中first是键（15），类型为int，second是值（2.7），类型为double。make_pair函数会自动使用你在多重映射声明（第9行）中为键和值指定的类型。第16行插入另一个键为15、值为99.3的pair对象。然后第18–19行输出键为15的对的数量。从C++11开始，你可以对pair对象使用列表初始化，因此第15行可以简化为

```
pairs.insert({ 15, 2.7 });
```

同样，C++11允许你使用列表初始化来初始化从函数返回的对象。例如，如果一个函数返回一个包含int和double的pair，你可以写：

```
return { 15, 2.7 };
```

第22–26行向多重映射中插入五个额外的对。第31–32行的基于范围的for语句输出多重映射的内容，包括键和值。我们使用关键字auto推断循环控制变量的类型（一个包含int键和double值的pair）。第32行访问多重映射中每个元素的当前pair的成员。请注意在输出中，键按升序出现。

### C++11：列表初始化键–值对容器

在本示例中，我们使用成员函数insert的单独调用将键–值对放入多重映射中。如果你预先知道键–值对，可以在创建多重映射时使用列表初始化。例如，以下语句用主初始化列表中的子列表表示的三个键–值对来初始化一个多重映射：

```
multimap< int, double, less< int > > pairs = {{ 10, 22.22 }, { 20, 9.345 }, { 5, 77.54 }};
```

## 15.6.4 map关联容器

map关联容器（来自头文件<map>）执行唯一键及其关联值的快速存储和检索。不允许重复键——每个键只能关联一个值。这称为一对一映射。例如，一家使用唯一员工编号（如100、200和300）的公司，可能有一个map，将员工编号与其电话分机号（分别为4321、4115和5217）关联起来。使用map时，你指定键并快速获取关联数据。在map的下标运算符[]中提供键，可以定位map中与该键关联的值。插入和删除操作可以在map中的任何位置进行。如果键的顺序不重要，可以改用unordered_map（头文件<unordered_map>）。

图15.18演示了一个map，并使用与图15.17相同的特性来演示下标运算符。第27–28行使用map类的下标运算符。当下标是map中已存在的键时（第27行），运算符返回对关联值的引用。当下标是map中不存在的键时（第28行），运算符将键插入map，并返回一个可用于将值与该键关联的引用。第27行将键25的值（之前在第16行中指定为33.333）替换为新值9999.99。第28行在map中插入一个新的键–值对（称为创建关联）。

```
// Fig. 15.18: fig15_18.cpp
// Standard Library class map class template.

#include <iostream>
#include <map> // map class-template definition
using namespace std;

int main()
{
   // map<int, double, less< int > > pairs;
   map < int, double, less< int > > pairs;

   // insert eight value_type objects in pairs
   pairs.insert( make_pair( 15, 2.7 ) );
   pairs.insert( make_pair( 30, 111.11 ) );
   pairs.insert( make_pair( 5, 1010.1 ) );
   pairs.insert( make_pair( 10, 22.22 ) );
   pairs.insert( make_pair( 25, 33.333 ) );
   pairs.insert( make_pair( 5, 77.54 ) ); // dup ignored
   pairs.insert( make_pair( 20, 9.345 ) ); // dup ignored
   pairs.insert( make_pair( 15, 99.3 ) ); // dup ignored
   cout << "pairs contains:\nKey\tValue\n";

   // walk through elements of pairs
   for ( auto mapItem : pairs )
      cout << mapItem.first << '\t' << mapItem.second << '\n';

   pairs[ 25 ] = 9999.99; // use subscripting to change value for key 25
   pairs[ 40 ] = 8765.43; // use subscripting to insert for key 40
   cout << "\nAfter subscript operations, pairs contains:\nKey\tValue\n";

   // use const_iterator to walk through elements of pairs
   for ( auto mapItem : pairs )
      cout << mapItem.first << '\t' << mapItem.second << '\n';
   cout << endl;
} // end main
```

```
pairs contains:
Key Value
5 1010.1
10 22.22
15 2.7
20 9.345
25 33.333
30 111.11
```

图15.18 | 标准库map类模板。（第1部分，共2部分。）

执行下标操作后，pairs包含：

| 键 | 值 |
|-----|-------|
| 5 | 1010.1 |
| 10 | 22.22 |
| 15 | 2.7 |
| 20 | 9.345 |
| 25 | 9999.99 |
| 30 | 111.11 |
| 40 | 8765.43 |

图15.18 | 标准库map类模板。（第2部分，共2部分。）

## 15.7 容器适配器

三种容器适配器是栈（stack）、队列（queue）和优先队列（priority_queue）。容器适配器不是一流容器，因为它们不提供可存储元素的实际数据结构实现，且适配器不支持迭代器。适配器类的优点在于你可以选择合适的底层数据结构。所有三个适配器类都提供成员函数push和pop，分别用于向每个适配器数据结构中正确插入元素和从每个适配器数据结构中正确移除元素。接下来的几个小节提供了适配器类的示例。

### 15.7.1 stack适配器

stack类（来自头文件<stack>）允许在称为顶端的一端对底层容器进行插入和删除操作，因此栈通常被称为后进先出（LIFO）数据结构。我们在第6.12节讨论函数调用栈时介绍过栈。栈可以使用vector、list或deque实现。本示例创建三个整数栈，分别使用vector、list和deque作为底层数据结构来表示栈。默认情况下，栈使用deque实现。栈操作包括：push用于在栈顶插入元素（通过调用底层容器的push_back函数实现），pop用于移除栈顶元素（通过调用底层容器的pop_back函数实现），top用于获取栈顶元素的引用（通过调用底层容器的back函数实现），empty用于判断栈是否为空（通过调用底层容器的empty函数实现），size用于获取栈中元素的数量（通过调用底层容器的size函数实现）。在第19章，我们将向你展示如何开发自定义栈模板。

图15.19演示了stack适配器类。第18、21和24行实例化三个stack适配器。第18行指定一个整数栈，使用默认的deque容器作为其底层数据结构。第21行指定一个整数栈，使用vector作为其底层数据结构。第24行指定一个整数栈，使用整数list作为其底层数据结构。

```
1 // Fig. 15.19: fig15_19.cpp
2 // Standard Library stack adapter class.
3 #include <iostream>
```

图15.19 | 标准库stack适配器类。（第1部分，共3部分。）

