

```cpp
case 4: // remove from end
   if ( ListObject.removeFromBack( value ) )
      cout << value << " removed from list\n";
   ListObject.print();
   break;
} // end switch
} while ( choice < 5 ); // end do...while

cout << "End list test\n\n";
} // end function testlist

int main()
{
   // test List of int values
   List< int > integerList;
   testList( integerList, "integer" );

   // test List of double values
   List< double > doubleList;
   testList( doubleList, "double" );
} // end main
```

测试整数值的列表
输入以下之一：
 1 在列表开头插入
 2 在列表末尾插入
 3 从列表开头删除
 4 从列表末尾删除
 5 结束列表处理
? 1
输入整数：1
列表为：1
? 1
输入整数：2
列表为：2 1
? 2
输入整数：3
列表为：2 1 3
? 2
输入整数：4
列表为：2 1 3 4
? 3
2 已从列表中删除
列表为：1 3 4
? 3
1 已从列表中删除
列表为：3 4
? 4
4 已从列表中删除
列表为：3
? 4
3 已从列表中删除
列表为空
? 5
结束列表测试
测试双精度值的列表
输入以下之一：
  1 在列表开头插入
  2 在列表末尾插入
  3 从列表开头删除
  4 从列表末尾删除
  5 结束列表处理
? 1
输入双精度数：1.1
列表为：1.1
? 1
输入双精度数：2.2
列表为：2.2 1.1
? 2
输入双精度数：3.3
列表为：2.2 1.1 3.3
? 2
输入双精度数：4.4
列表为：2.2 1.1 3.3 4.4
? 3
2.2 已从列表中删除
列表为：1.1 3.3 4.4
? 3
1.1 已从列表中删除
列表为：3.3 4.4
? 4
4.4 已从列表中删除
列表为：3.3
? 4
3.3 已从列表中删除
列表为空
? 5
结束列表测试
所有节点已销毁
所有节点已销毁

图 19.3 | 操作链表。（第 3 部分，共 3 部分）

## 类模板 ListNode

图 19.3 使用了类模板 ListNode（图 19.4）和 List（图 19.5）。每个 List 对象中都封装了一个由 ListNode 对象组成的链表。类模板 ListNode（图 19.4）包含私有成员 data 和 nextPtr（第 27–28 行），一个构造函数（第 16–20 行）用于初始化这些成员，以及函数 getData（第 22–25 行）用于返回节点中的数据。成员 data 存储类型为 NODETYPE 的值，即传递给类模板的类型参数。成员 nextPtr 存储指向链表中下一个 ListNode 对象的指针。ListNode 类模板定义的第 13 行将类 ListNode<NODETYPE> 声明为友元。这使得类模板 List 的特定特化版本的所有成员函数成为类 ListNode 对应特化版本的友元，因此它们可以访问该类型 ListNode 对象的私有成员。我们这样做是为了性能，并且因为这两个类紧密耦合——只有类模板 List 操作类模板 ListNode 的对象。由于 ListNode 类模板参数 NODETYPE 在友元声明中用作 List 的模板实参，因此特定类型特化的 ListNode 只能由同类型特化的 List 处理（例如，管理 int 值的 List 管理存储 int 值的 ListNode 对象）。要在第 13 行使用类型名 ListNode<NODETYPE>，编译器需要知道类模板 List 存在。第 8 行是所谓的类模板 List 的前置声明。前置声明告诉编译器某个类型存在，即使它尚未定义。

> **错误预防提示 19.1**
> 将 nextPtr 赋给新节点的链接成员。指针在使用前必须初始化。

```cpp
// Fig. 19.4: ListNode.h
// ListNode class-template definition.
#ifndef LISTNODE_H
#define LISTNODE_H

// forward declaration of class List required to announce that class
// List exists so it can be used in the friend declaration at line 13
template< typename NODETYPE > class List;

template< typename NODETYPE >
class ListNode
{
friend class List< NODETYPE >; // make List a friend

public:
explicit ListNode( const NODETYPE &info ) // constructor
: data( info ), nextPtr( nullptr )
{
// empty body
} // end ListNode constructor

NODETYPE getData() const; // return data in node
{
return data;
} // end function getData

private:
NODETYPE data; // data
ListNode< NODETYPE > *nextPtr; // next node in list
}; // end class ListNode

#endif
```

图 19.4 | 类模板 ListNode 的定义。

## 类模板 List

类模板 List（图 19.5）的第 148–149 行声明了私有数据成员 firstPtr 和 lastPtr——分别指向 List 的第一个和最后一个 ListNode 的指针。默认构造函数（第 14–18 行）将两个指针都初始化为 nullptr。析构函数（第 21–40 行）在销毁 List 时销毁 List 的所有 ListNode 对象。List 的主要函数是 insertAtFront（第 43–54 行）、insertAtBack（第 57–68 行）、removeFromFront（第 71–88 行）和 removeFromBack（第 91–117 行）。我们将在图 19.5 之后分别讨论这些函数。函数 isEmpty（第 120–123 行）称为谓词函数——它不会修改 List，而是确定 List 是否为空。如果为空，则返回 true；否则返回 false。函数 print（第 126–145 行）显示 List 的内容。实用函数 getNewNode（第 152–155 行）返回一个动态分配的 ListNode 对象。该函数由 insertAtFront 和 insertAtBack 函数调用。

```cpp
// Fig. 19.5: List.h
// List class-template definition.

#ifndef LIST_H
#define LIST_H


#include <iostream>
#include "ListNode.h" // ListNode class definition

template< typename NODETYPE >
class List
{
public:
// default constructor
   List()
   : firstPtr( nullptr ), lastPtr( nullptr )
   {
   } // empty body

   // end List constructor

   // destructor
   ~List()
   {
      if ( !isEmpty() ) // List is not empty
      {
         std::cout << "Destroying nodes ...\n";

         ListNode< NODETYPE > *currentPtr = firstPtr;
         ListNode< NODETYPE > *tempPtr = nullptr;

         while ( currentPtr != nullptr ) // delete remaining nodes
         {
            tempPtr = currentPtr;
            std::cout << tempPtr->data << " \n";
            currentPtr = currentPtr->nextPtr;
            delete tempPtr;
         } // end while
      } // end if

      std::cout << "All nodes destroyed\n\n";
   } // end List destructor
```

图 19.5 | 类模板 List 的定义。（第 1 部分，共 4 部分）。

```cpp
std::cout << "All nodes destroyed\n\n";
} // end List destructor

// insert node at front of list
void insertAtFront( const NODETYPE &value )
{
   ListNode< NODETYPE > *newPtr = getNewNode( value ); // new node

   if ( isEmpty() ) // List is empty
      firstPtr = lastPtr = newPtr; // new list has only one node
   else // List is not empty
   {
      newPtr->nextPtr = firstPtr; // point new node to old 1st node
      firstPtr = newPtr; // aim firstPtr at new node
   } // end else
} // end function insertAtFront

// insert node at back of list
void insertAtBack( const NODETYPE &value )
{
   ListNode< NODETYPE > *newPtr = getNewNode( value ); // new node

   if ( isEmpty() ) // List is empty
      firstPtr = lastPtr = newPtr; // new list has only one node
   else // List is not empty
   {
      lastPtr->nextPtr = newPtr; // update previous last node
      lastPtr = newPtr; // new last node
   } // end else
} // end function insertAtBack

// delete node from front of list
bool removeFromFront( NODETYPE &value )
{
   if ( isEmpty() ) // List is empty
      return false; // delete unsuccessful
   else
   {
      ListNode< NODETYPE > *tempPtr = firstPtr; // hold item to delete

      if ( firstPtr == lastPtr ) // no nodes remain after removal
         firstPtr = lastPtr = nullptr;
      else
         firstPtr = firstPtr->nextPtr; // point to previous 2nd node

      value = tempPtr->data; // return data being removed
      delete tempPtr; // reclaim previous front node
      return true; // delete successful
   } // end else
} // end function removeFromFront
```

```cpp
// delete node from back of list
bool removeFromBack( NODETYPE &value )
{
   if ( isEmpty() ) // List is empty
      return false; // delete unsuccessful
   else
   {
      ListNode< NODETYPE > *tempPtr = lastPtr; // hold item to delete

      if ( firstPtr == lastPtr ) // List has one element
         firstPtr = lastPtr = nullptr; // no nodes remain after removal
      else
      {
         ListNode< NODETYPE > *currentPtr = firstPtr;

         // Locate second-to-last element
         while ( currentPtr->nextPtr != lastPtr ) // move to next node
            currentPtr = currentPtr->nextPtr; // move to next node

         lastPtr = currentPtr; // remove last node
         currentPtr->nextPtr = nullptr; // this is now the last node
      } // end else

      value = tempPtr->data; // return value from old last node
      delete tempPtr; // reclaim former last node
      return true; // delete successful
   } // end else
} // end function removeFromBack

// is List empty?
bool isEmpty() const
{
   return firstPtr == nullptr;
} // end function isEmpty

// display contents of List
void print() const
{
   if ( isEmpty() ) // List is empty
   {
      std::cout << "The list is empty\n\n";
      return;
   } // end if

   ListNode< NODETYPE > *currentPtr = firstPtr;

   std::cout << "The list is: ";

   while ( currentPtr != nullptr ) // get element data
   {
      std::cout << currentPtr->data << ' ';
      currentPtr = currentPtr->nextPtr;
   } // end while
}
```

