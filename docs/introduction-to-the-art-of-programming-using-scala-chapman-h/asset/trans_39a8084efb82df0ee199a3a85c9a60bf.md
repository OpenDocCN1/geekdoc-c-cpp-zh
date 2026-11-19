
## 单向链表

![](img/ac77fa5629f6b6775571d77945ea990e_693_0.png)

## 双向链表

![](img/ac77fa5629f6b6775571d77945ea990e_693_1.png)

图 25.1: 此图展示了不同形式链表的基本结构。

元素。如果仅知道第一个元素的位置，链表由存储单个元素并相互链接的节点组成。内存中的组织实际上是随机的，因此从一个节点只能直接到达它链接的其他节点。存在多种具有这种形式的链式数据结构。链表具有顺序结构，每个节点将链接到其后的节点，并可能链接到其前的节点。当只有一个指向下一个节点的链接时，它称为单向链表。当同时有指向前一个节点和下一个节点的链接时，它称为双向链表。

图 25.1 展示了多种不同类型链表的图形表示。在此图中，每个节点由一组方框表示。对于单向链表，第一个方框表示指向该节点中存储数据的引用，而第二个方框表示指向下一个节点的引用。箭头显示引用指向的位置。数据未显示箭头，因为这通常与功能无关。从某种意义上说，列表不关心它们包含什么。这种图形表示对于理解用于操作链表的代码非常有帮助。

从图中可以看出，单向链表和双向链表都可以设置为常规或循环配置。在常规配置中，列表的末端（第一个或最后一个元素）由空引用表示。在循环配置中，这指回列表的另一端。

程序必须始终跟踪链表中至少一个元素。对于常规单向链表，这必须是头节点。列表中的所有元素都可从头节点到达，但由于引用是单向的，如果你丢失了对头节点的引用，那么你保留的节点之前的任何节点都将丢失。图中在列表的另一端显示了指向尾节点的另一个引用。存储尾节点通常不是必需的，但它可以使某些操作快得多。特别是，如果不跟踪尾节点，向可变列表末尾添加元素是 O(1)，如果跟踪尾节点，也可以在 O(1) 时间内完成。出于这个原因，在我们最终的可变单向链表中将跟踪尾节点，尽管这会给代码增加相当多的复杂度。

## 25.4 可变单向链表

我们将实现的第一种链表形式是一个非常基本的可变单向链表。我们将仅包含上面列出的四个方法，尽管这种最小的实现并不十分有用。从这里开始具有指导意义，以便其他方法的细节不会妨碍你的理解。

下面的类展示了这样的链表可能是什么样子。get 和 set 方法已更改为 apply 和 update，以利用 Scala 针对这些特殊方法的语法规则，但其中的逻辑未更改。

```scala
package scalabook.adt

/**
 * This is a very simple implementation of a basic linked list.
 * @tparam A the type stored in the list.
 */
class SinglyLinkedList[A] {
  private class Node(var data:A, var next:Node)
  private var head:Node = null

  /**
   * These methods gets the value at a specified index. If the index is beyond the
   * length of the list a NullPointerException will be thrown.
   * @param index the index to get.
   * @return the value at that index.
   */
  def apply(index:Int) : A = {
    assert(index>=0)
    var rover = head
    for(i <- 0 until index) rover = rover.next
    rover.data
  }

  /**
   * Sets the value at a particular index in the list. If the index is beyond the
   * length of the list a NullPointerException will be thrown.
   * @param index the index to set the value at.
   * @param data the value to store at that index.
   */
  def update(index:Int, data:A) {
    assert(index>=0)
    var rover = head
    for(i <- 0 until index) rover = rover.next
    val ret = rover.data
    rover.data = data
    ret
  }

  /**
   * Inserts a new value at a particular index in the list. If the index is beyond
   * the length of the list a NullPointerException will be thrown.
   * @param index the index to set the value at.
   * @param data the value to insert at that index.
   */
  def insert(index:Int, data:A) {
    assert(index>=0)
    if(index==0)
      head = new Node(data,head)
    else {
      var rover = head
      for(i <- 0 until index-1) rover = rover.next
      rover.next = new Node(data,rover.next)
    }
  }

  /**
   * Removes a particular index from the list. If the index is beyond the length
   * of the list a NullPointerException will be thrown.
   * @param index the index to remove.
   * @return The data value that had been stored at that index.
   */
  def remove(index:Int) : A = {
    assert(index>=0)
    if(index==0)
      val ret = head.data
      head = head.next
    else {
      var rover = head
      for(i <- 0 until index-1) rover = rover.next
      val ret = rover.data
      rover.next = rover.next.next
      ret
    }
  }
}
```

该类采用名为 A 的类型参数，表示列表包含的数据类型。该类包含一个名为 Node 的小型私有类，用于存储对数据的引用和对下一个节点的引用。链表类还在名为 head 的变量中跟踪列表的头节点。

类中的四个方法都非常简单，并且包含非常相似的结构。

让我们首先看看 apply 方法。它以 assert 开头，以确保索引不小于零。注释还指出，如果提供超出列表长度的索引，将抛出 NullPointerException。虽然这足以满足我们当前的需求，但这不是理想的行为。更好的做法是，当请求超出范围的索引时，抛出带有所请求内容和数量信息的适当异常。这一缺陷将在后面出现的更完整的实现中得到纠正。

类中的所有方法都声明了一个名为 rover 的变量，用于遍历列表。对于数组，我们通过使用索引计数来移动元素。节点在内存中不必是连续的，因此我们必须通过从一个节点跟随引用到另一个节点来遍历元素。这就是 for 循环内部的赋值 rover = rover.next 所做的。

问题：你如何从这个简单的链表实现中删除重复代码？

insert 和 remove 方法具有一个 apply 和 update 都缺少的元素，即处理列表开头的特殊情况。insert 和 remove 都会修改列表中的引用，并且必须包含当该引用是第一个元素时的特殊情况。常规情况修改 next 引用，而特殊情况修改 head。

读者还应注意，insert 和 remove 中的 for 循环只运行 n - 1 次。这是因为在单向链表中，添加或删除节点需要修改其前一个节点的 next 引用。如果你想删除索引 3 处的节点，你必须拥有索引 2 处节点的引用，并将其 next 引用更改为指向当前位于索引 4 的节点。这就是在行 rover.next = rover.next.next 中发生的情况。如果 rover 一直走到我们想要删除的节点，我们将无法访问需要修改的引用，因为无法在单向链表中向后移动。

为了让自己相信这段代码有效，我们可以实现以下进行一些最小检查的测试。

```scala
package test.scalabook.adt

import org.junit._
import org.junit.Assert._
import scalabook.adt._

class TestSinglyLinkedList {
var list:SinglyLinkedList[Int] = null

@Before def setup {
list = new SinglyLinkedList[Int]
}

@Test def appendOne {
list.insert(0,10)
assertEquals(10,list(0))
}

@Test def insertTwo {
list.insert(0,10)
list.insert(0,20)
```
