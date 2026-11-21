

## 常见编程错误 15.3

通常，擦除操作会销毁从容器中擦除的对象。但是，擦除包含指向动态分配对象的指针的元素不会删除动态分配的内存——这可能导致内存泄漏。如果该元素是 unique_ptr，则 unique_ptr 会被销毁，动态分配的内存会被删除。如果该元素是 shared_ptr，则指向动态分配对象的引用计数会递减，且仅当引用计数达到 0 时才会删除内存。

## vector 成员函数 insert 带三个参数（范围插入）

第 55 行演示了 insert 函数的一个版本，该版本使用第二个和第三个参数来指定值序列（在此例中，来自数组 values）中应插入到 vector 的起始位置和结束位置。请记住，结束位置指定序列中最后一个要插入的元素之后的位置；复制操作会进行到该位置，但不包括该位置。从 C++11 开始，此成员函数 insert 的版本返回指向第一个插入项的迭代器——如果未插入任何内容，则函数返回其第一个参数。

## vector 成员函数 clear

最后，第 60 行使用函数 clear（除 array 外，所有头等容器中都有）来清空 vector——这不一定会将 vector 的任何内存返回给系统。[注：我们将在接下来的几个节中介绍许多常见的容器成员函数。我们还将介绍更多特定于每个容器的函数。]

## 15.5.2 list 序列容器

list 序列容器（来自头文件 <list>）允许在容器的任何位置进行插入和删除操作。如果大部分插入和删除操作发生在容器的两端，则 deque 数据结构（第 15.5.3 节）提供了更高效的实现。类模板 list 实现为双向链表——列表中的每个节点都包含指向列表中前一个节点和下一个节点的指针。这使得类模板 list 能够支持双向迭代器，从而允许向前和向后遍历容器。任何需要输入、输出、前向或双向迭代器的算法都可以作用于 list。许多 list 成员函数将容器的元素作为有序元素集合进行操作。

## C++11: forward_list 容器

C++11 现在包含新的 forward_list 序列容器（头文件 <forward_list>），其实现为单向链表——列表中的每个节点都包含指向列表中下一个节点的指针。这使得类模板 forward_list 能够支持前向迭代器，从而允许向前遍历容器。任何需要输入、输出或前向迭代器的算法都可以作用于 forward_list。

## list 成员函数

除了图 15.2 中的成员函数以及第 15.5 节讨论的所有序列容器的常见成员函数之外，类模板 list 还提供其他成员函数，包括 splice、push_front、pop_front、remove、remove_if、unique、merge、reverse 和 sort。这些成员函数中的几个是第 16 章介绍的标准库算法的 list 优化实现。push_front 和 pop_front 也由 forward_list 和 deque 支持。图 15.13 演示了类 list 的几个特性。请记住，图 15.10–15.11 中介绍的许多函数可以与类 list 一起使用，因此我们在本示例的讨论中侧重于新特性。

```
// Fig. 15.13: fig15_13.cpp
// Standard library list class template.
#include <iostream>
#include <array>
#include <list> // list class-template definition
#include <algorithm> // copy algorithm
#include <iterator> // ostream_iterator
using namespace std;

// prototype for function template printList
template < typename T > void printList( const list< T > &listRef );

int main()
{
   const size_t SIZE = 4;
   array< int, SIZE > values = { 2, 6, 4, 8 };
   list< int > values1; // create list of ints
   list< int > otherValues; // create list of ints

   // insert elements in values
   values.push_front( 1 );
   values.push_front( 2 );
   values.push_back( 4 );
   values.push_back( 3 );

   cout << "values contains: ";
   printList( values );

   values.sort(); // sort values
   cout << "\nvalues after sorting contains: ";
   printList( values );

   // insert elements of ints into otherValues
   otherValues.insert( otherValues.cbegin(), values.cbegin(), values.cend() );

   cout << "\nAfter insert, otherValues contains: ";
   printList( otherValues );

   // remove otherValues elements and insert at end of values
   values.splice( values.cend(), otherValues );
   cout << "\nAfter splice, values contains: ";
   printList( values );

   values.sort(); // sort values
   cout << "\nAfter sort, values contains: ";
   printList( values );
}
```

图 15.13 | 标准库 list 类模板。（第 1 部分，共 3 部分。）

```
// insert elements of ints into otherValues
otherValues.insert( otherValues.cbegin(), values.cbegin(), values.cend() );
otherValues.sort(); // sort the list
cout << "\nAfter insert and sort, otherValues contains: ";
printList( otherValues );

// remove otherValues elements and insert into values in sorted order
values.merge( otherValues );
cout << "\nAfter merge, values contains: ";
printList( values );
cout << "\notherValues contains: ";
printList( otherValues );

values.pop_front(); // remove element from front
values.pop_back(); // remove element from back
cout << "\nAfter pop_front and pop_back,\n values contains: ";
printList( values );

values.unique(); // remove duplicate elements
cout << "\nAfter unique, values contains: ";
printList( values );

// swap elements of values and otherValues
values.swap( otherValues );
cout << "\nAfter swap,\n values contains: ";
printList( values );
cout << "\n otherValues contains: ";
printList( otherValues );

// replace contents of values with elements of otherValues
values.assign( otherValues.cbegin(), otherValues.cend() );
cout << "\nAfter assign, values contains: ";
printList( values );

// remove otherValues elements and insert into values in sorted order
values.merge( otherValues );
cout << "\nAfter merge, values contains: ";
printList( values );

values.remove( 4 ); // remove all 4s
cout << "\nAfter remove( 4 ), values contains: ";
printList( values );
cout << endl;
} // end main

// printList function template definition; uses
// ostream_iterator and copy algorithm to output list elements
template < typename T > void printList( const list< T > &listRef )
{
if ( !listRef.empty() ) // list is empty
cout << "List is empty";
else
{
ostream_iterator< T > output( cout, " " );
copy( listRef.cbegin(), listRef.cend(), output );
} // end else
} // end function printList
```

```
values contains: 2 1 4 3
values after sorting contains: 1 2 3 4
After insert, otherValues contains: 2 6 4 8
After splice, values contains: 1 2 3 4 2 6 4 8
After sort, values contains: 1 2 2 3 4 4 6 8
After unique, values contains: 1 2 3 4 6 8
After merge, values contains: 1 2 2 2 3 4 4 4 6 6 8 8
otherValues contains: List is empty
After pop_front and pop_back,
 values contains: 2 2 3 4 4 6 6 8
After remove_if:
values contains: 2 3 4 6 8
After swap,
 values contains: List is empty
 otherValues contains: 2 3 4 6 8
After assign, values contains: 2 3 4 4 6 6 8 8
After merge, values contains: 2 2 3 3 4 4 6 6 8 8
After remove( 4 ), values contains: 2 2 3 3 6 6 8 8
```

图 15.13 | 标准库 list 类模板。（第 3 部分，共 3 部分。）

## 创建 list 对象

第 17–18 行实例化两个可存储 int 的 list 对象。第 21–22 行使用函数 push_front 在列表开头插入整数。函数 push_front 特定于类 forward_list、list 和 deque。第 23–24 行使用函数 push_back 在 values 末尾插入整数。函数 push_back 适用于所有序列容器，但 array 和 forward_list 除外。

## list 成员函数 sort

第 29 行使用 list 成员函数 sort 将列表中的元素按升序排列。[注：这与标准库算法中的 sort 不同。] 函数 sort 的第二个版本允许你提供一个二元谓词函数，该函数接受两个参数（列表中的值），执行比较并返回一个 bool 值，以指示第一个参数在排序后的内容中是否应排在第二个参数之前。此函数决定列表元素的排序顺序。此版本对于存储指针而非值的列表可能特别有用。[注：我们在图 16.3 中演示了一元谓词函数。一元谓词函数接受单个参数，使用该参数执行比较并返回一个 bool 值以指示结果。]

## list 成员函数 splice

第 39 行使用 list 函数 splice 删除 otherValues 中的元素，并将它们插入到 values 中，位置在作为第一个参数指定的 splice 位置之前。此函数还有另外两个版本。带三个参数的函数 splice 允许从作为第二个参数指定的容器中，根据第三个参数中迭代器指定的位置删除一个元素。带四个参数的函数 splice 使用

