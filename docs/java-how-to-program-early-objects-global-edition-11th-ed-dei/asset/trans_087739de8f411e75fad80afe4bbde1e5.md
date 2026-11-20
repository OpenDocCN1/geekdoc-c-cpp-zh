

仔细引导你了解高级语言的规范，并描述你将每条高级语言语句转换为机器语言指令所需的算法。如果你喜欢接受挑战，可以尝试练习中建议的对编译器和 Simpletron 模拟器的增强。

## 21.2 自引用类

自引用类包含一个引用同一类类型的另一个对象的实例变量。例如，泛型 Node 类声明

```
class Node<E> {
   private E data;
   private Node<E> nextNode; // reference to next linked node
   public Node( E data ) { /* constructor body */ }
   public void setData( E data ) { /* method body */ }
   public E getData() { /* method body */ }
   public void setNextNode( Node<E> next ) { /* method body */ }
   public Node<E> getNext() { /* method body */ }
}
```

包含两个私有实例变量——data（泛型类型 E）和 Node<E> 变量 nextNode。变量 nextNode 引用一个 Node<E> 对象，即此处正在声明的同一类的对象——因此称为“自引用类”。字段 nextNode 是一个链接——它将类型为 Node<E> 的对象“链接”到同一类型的另一个对象。类型 Node<E> 还具有五个方法：一个接收值以初始化 data 的构造函数、一个用于设置 data 值的 setData 方法、一个用于返回 data 值的 getData 方法、一个用于设置 nextNode 值的 setNext 方法以及一个用于返回下一个节点引用的 getNext 方法。

程序可以将自引用对象链接在一起，形成列表、队列、栈和树等有用的数据结构。图 21.1 说明了两个链接在一起的自引用对象形成一个列表——15 和 10 是 Node<Integer> 对象中的数据值。反斜杠 (\)——表示 null 引用——被放置在第二个自引用对象的链接成员中，以指示该链接不引用另一个对象。反斜杠仅用于说明；它不对应 Java 中的反斜杠字符。按照惯例，在代码中我们使用 null 来指示数据结构的结束。

![](img/4280821619cd5e3c795c4b5e26f298e0_900_0.png)

图 21.1 | 链接在一起的自引用类对象。

## 21.3 动态内存分配

创建和维护动态数据结构需要动态内存分配——允许程序在执行时获取更多内存空间以容纳新节点，并释放不再需要的空间。请记住，Java 不要求你显式释放动态分配的内存。相反，Java 会对程序中不再被引用的对象执行自动垃圾回收。

动态内存分配的限制可以大到计算机中可用物理内存的数量或虚拟内存系统中可用磁盘空间的数量。通常限制要小得多，因为计算机的可用内存必须在许多应用程序之间共享。

声明和类实例化表达式

```
// 10 is nodeToAdd's data
Node<Integer> nodeToAdd = new Node<Integer>(10);
```

分配一个 Node<Integer> 对象并返回对其的引用，该引用被赋给 nodeToAdd。如果可用内存不足，前面的表达式会抛出 OutOfMemoryError。以下各节将讨论列表、栈、队列和树——它们都使用动态内存分配和自引用类来创建动态数据结构。

## 21.4 链表

链表是自引用类对象（称为节点）的线性集合（即序列），通过引用链接连接——因此称为“链表”。通常，程序通过对第一个节点的引用来访问链表。程序通过前一个节点中存储的链接引用来访问每个后续节点。按照惯例，列表中最后一个节点的链接引用设置为 null 以指示“列表结束”。数据动态地存储在链表中并从中删除——程序根据需要创建和删除数据节点。栈和队列也是线性数据结构，正如我们将看到的，它们是链表的受限版本。树是非线性数据结构。

数据列表可以存储在常规 Java 数组中，但链表提供了几个优势。当要在数据结构中表示的数据元素数量不可预测时，链表很合适。链表是动态的，因此列表的长度可以根据需要增加或减少，而常规 Java 数组的大小无法更改——它在程序创建数组时固定。[当然，ArrayList 可以增长和缩小。] 常规数组可能会填满。链表只有在系统内存不足以满足动态存储分配请求时才会填满。包 java.util 包含类 LinkedList（在第 16 章中讨论），用于在程序执行期间实现和操作增长和缩小的链表。

> 性能提示 21.1 定位插入点后，向链表中插入速度很快——只需修改两个引用。所有现有节点对象都保留在内存中的当前位置。

只需在列表中适当的位置插入每个新元素，即可使链表保持有序。（当然，定位适当的插入点需要时间。）现有列表元素不需要移动。

> 性能提示 21.2 在有序数组中插入和删除可能很耗时——插入或删除元素后的所有元素都必须适当移动。

### 21.4.1 单链表

链表节点通常不是在内存中连续存储的。相反，它们在逻辑上是连续的。图 21.2 说明了带有多个节点的链表。此图展示了一个单链表——每个节点包含一个指向列表中下一个节点的引用。通常，链表被实现为双向链表——每个节点包含一个指向列表中下一个节点的引用和一个指向前一个节点的引用。

性能提示 21.3 数组的元素在内存中是连续的。这允许立即访问任何数组元素，因为其地址可以直接作为从数组开头的偏移量来计算。链表不提供这种即时访问——只能通过从前面（或在双向链表中从后面）遍历列表来访问元素。

![](img/4280821619cd5e3c795c4b5e26f298e0_902_0.png)

图 21.2 | 链表的图形表示。

### 21.4.2 实现泛型列表类

图 21.3–21.4 的程序使用我们的泛型 List 类的一个对象来操作各种对象的列表。该程序由三个类组成——ListNode（图 21.3，第 8–28 行）、List（图 21.3，第 31–132 行）和 ListTest（图 21.4）。每个 List 对象中封装了一个 ListNode 对象的链表。

[注意：List 和 ListNode 类被放在包 com.deitel.datastructures 中，以便在本章中重复使用。在第 21.4.10 节中，我们讨论包语句（图 21.3 的第 3 行），并展示如何编译和运行使用您自己包中的类的程序。]

```
1 // Fig. 21.3: List.java
2 // ListNode and List class declarations.
3 package com.deitel.datastructures;
4 
5 import java.util.NoSuchElementException;
6 
7 // class to represent one node in a list
8 class ListNode<E> 
9 { // package access members; List can access these directly
10 E data; // data for this node
11 ListNode<E> nextNode; // reference to the next node in the list
12 
13 // constructor creates a ListNode that refers to object
14 ListNode( E object ) { this( object, null ); }
15
```

图 21.3 | ListNode 和 List 类声明。（第 1 部分，共 4 部分。）

```
// constructor creates ListNode that refers to the specified
// object and to the next ListNode
ListNode(E object, ListNode<E> node) {
data = object;
nextNode = node;
}

// return reference to data in node
E getData() { return data; }

// return reference to next node in list
ListNode<E> getNext() { return nextNode; }
}

// class List definition
public class List<E> {
private ListNode<E> firstNode;
private ListNode<E> lastNode;
private String name; // string like "list" used in printing

// constructor creates empty List with "list" as the name
public List() { this("list"); }

// constructor creates an empty List with a name
public List(String name) {
name = name;
firstNode = lastNode = null;
}

// insert item at front of List
public void insertAtFront(E insertItem) {
if (isEmpty()) { // firstNode and lastNode refer to same object
firstNode = lastNode = new ListNode<E>(insertItem);
}
else { // firstNode refers to new node
firstNode = new ListNode<E>(insertItem, firstNode);
}
}

// insert item at end of List
public void insertAtBack(E insertItem) {
if (isEmpty()) { // firstNode and lastNode refer to same object
firstNode = lastNode = new ListNode<E>(insertItem);
}
else { // lastNode's next refers to new node
lastNode = lastNode.nextNode = new ListNode<E>(insertItem);
}
}

// remove first node from List
public E removeFromFront() throws NoSuchElementException {
if (isEmpty()) { // throw exception if List is empty
```

图 21.3 | ListNode 和 List 类声明。（第 2 部分，共 4 部分。）

