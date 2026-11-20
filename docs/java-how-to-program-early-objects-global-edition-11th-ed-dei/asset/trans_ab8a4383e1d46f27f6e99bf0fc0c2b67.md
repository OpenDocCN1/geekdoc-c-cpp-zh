

```java
private List<E> stacklist;
// constructor
public Stack() { stacklist = new List<E>("stack"); }
// add object to stack
public void push(E object) { stacklist.insertAtFront(object); }
// remove element from stack
public E pop() throws NoSuchElementException {
   return stacklist.removeFromFront();
}
// determine if stack is empty
public boolean isEmpty() { return stacklist.isEmpty(); }
// output stack contents
public void print() { stacklist.print(); }
```

图 21.9 | Stack 使用组合的 List 对象。（第 2 部分，共 2 部分。）

### Stack<E> 方法

类 Stack<E> 有四个方法——push、pop、isEmpty 和 print——它们本质上是 List<E> 的 insertAtFront、removeFromFront、isEmpty 和 print 方法。List<E> 的其他方法（例如 insertAtBack 和 removeFromBack）不应对 Stack<E> 客户端代码可访问——通过组合一个私有 List<E>（第 8 行）来实现我们 Stack<E> 的功能，而不是继承，使我们能够隐藏其余的 List<E> 方法。

我们将每个 Stack<E> 方法实现为对 List<E> 方法的调用。这称为委托——每个 Stack<E> 方法将其工作委托给相应的 List<E> 方法。具体来说，Stack<E> 委托对 List<E> 方法 insertAtFront（第 14 行）、removeFromFront（第 18 行）、isEmpty（第 22 行）和 print（第 25 行）的调用。

### 测试类 Stack<E>

类 StackTest（图 21.10）创建一个名为 stack 的 Stack<Integer> 对象（第 8 行）。程序将 int 值压入栈中（第 11、13、15 和 17 行）。自动装箱将每个参数转换为 Integer。第 21–33 行从栈中弹出对象。如果在空栈上调用 pop，该方法会抛出 NoSuchElementException。在这种情况下，程序会显示异常的堆栈跟踪，该跟踪显示异常发生时程序执行栈上的方法。程序在每次 pop 操作后输出栈的内容。使用以下命令编译和运行类 StackTest：

```
javac -cp ... StackTest.java
java -cp ... StackTest
```

```java
1 // Fig. 21.10: StackTest.java
2 // Stack manipulation program.
3 import com.deitel.datastructures.Stack;
import java.util.NoSuchElementException;

public class StackTest {
   public static void main(String[] args) {
      Stack<Integer> stack = new Stack<>(); // uses default constructor

      // use push method
      stack.push(-1);
      stack.push(0);
      stack.push(0);
      stack.push(0);
      stack.push(0);
      stack.push(0);
      stack.push(5);
      stack.push(0);

      // remove items from stack
      boolean continueLoop = true;

      while (continueLoop) {
         try {
            int removedItem = stack.pop(); // remove top element
            System.out.printf("%d popped%n", removedItem);
            stack.print();
         } // end try
         catch (NoSuchElementException noSuchElementException) {
            continueLoop = false;
            noSuchElementException.printStackTrace();
         } // end catch
      } // end while
   } // end main
} // end class StackTest
```

图 21.10 | 栈操作程序。（第 1 部分，共 2 部分。）

```
The stack is: -1
The stack is: 0 -1
The stack is: 1 0 -1
The stack is: 5 1 0 -1

5 popped
The stack is: 1 0 -1

1 popped
The stack is: 0 -1

0 popped
The stack is: -1

-1 popped
Empty stack.
java.util.NoSuchElementException: stack is empty
   at com.deitel.datastructures.List.removeFromFront(List.java:68)
   at com.deitel.datastructures.Stack.pop(Stack.java:18)
   at StackTest.main(StackTest.java:25)
```

图 21.10 | 栈操作程序。（第 2 部分，共 2 部分。）

## 21.6 队列

另一种常用的数据结构是队列。队列类似于超市的结账队伍——收银员先为队首的人服务。其他顾客只能在队尾进入并等待服务。

### 队列操作

队列节点只能从队列的头部（或前端）移除，并且只能在尾部（或末端）插入。因此，队列是一种先进先出（FIFO）数据结构。插入和移除操作分别称为 enqueue 和 dequeue。

### 队列应用

队列在计算机系统中有许多用途。计算机 CPU 的每个核心一次只能服务一个应用程序。每个需要处理器时间的应用程序都可以放入队列。队列中的应用程序将是下一个获得服务的。随着前面的应用程序获得服务，每个应用程序逐渐移到队首。

队列还用于支持打印假脱机。例如，一台打印机可能被网络上的所有用户共享。许多用户可以向打印机发送打印作业，即使打印机已经忙碌。这些打印作业可以放入队列，直到打印机可用。一个名为假脱机程序的程序管理队列，以确保在每个打印作业完成后，将下一个作业发送到打印机。

信息包在计算机网络中也会在队列中等待。每当一个数据包到达网络节点时，它必须沿着通往其最终目的地的路径被路由到下一个节点。路由节点一次只能路由一个数据包，因此额外的数据会被入队，直到路由器可以路由它们。

计算机网络中的文件服务器处理网络中许多客户端的文件访问请求。服务器有有限的能力来服务客户端请求。当该容量被超过时，客户端请求会在队列中等待。

### 包含 List<E> 的 Queue<E> 类

图 21.11 创建一个包含 List<E>（图 21.13）对象的 Queue<E> 类，并提供 enqueue、dequeue、isEmpty 和 print 方法。类 List<E> 包含一些方法（例如 insertAtFront 和 removeFromBack），这些方法不应通过 Queue<E> 的公共接口访问。使用组合使我们能够将类 List<E> 的其他公共方法隐藏在 Queue<E> 的客户端代码之外。每个 Queue<E> 方法都委托给一个 List<E> 方法——enqueue 调用 List<E> 方法 insertAtBack（图 21.11，第 14 行），dequeue 调用 List<E> 方法 removeFromFront（第 18 行），isEmpty 调用 List<E> 方法 isEmpty（第 22 行），print 调用 List<E> 方法 print（第 25 行）。为了复用，类 Queue<E> 在包 com.deitel.datastructures 中声明。同样，我们不导入 List<E>，因为它在同一个包中。

```java
// Fig. 21.11: Queue.java
// Queue uses class List.

package com.deitel.datastructures;
import java.util.NoSuchElementException;

public class Queue<E> {
   private List<E> queueList;
   // constructor
   public Queue() { queueList = new List<E>("queue"); }
   // add object to queue
   public void enqueue(E object) { queueList.insertAtBack(object); }
   // remove object from queue
   public E dequeue() throws NoSuchElementException {
      return queueList.removeFromFront();
   }
   // determine if queue is empty
   public boolean isEmpty() { return queueList.isEmpty(); }
   // output queue contents
   public void print() { queueList.print(); }
}
```

**图 21.11** | 队列类 List。（第 2 部分，共 2 部分。）

测试类 Queue<E> 类 QueueTest 的（图 21.12）main 方法创建并初始化 Queue<E> 变量 queue（第 8 行）。第 11、13、15 和 17 行入队四个整数，利用自动装箱将 Integer 对象插入队列。第 21–33 行按先进先出顺序出队对象。当队列为空时，方法 dequeue 抛出 NoSuchElementException，程序显示异常的堆栈跟踪。

```java
// Fig. 21.12: QueueTest.java
// Class QueueTest.
import com.deitel.datastructures.Queue;
import java.util.NoSuchElementException;

public class QueueTest {
   public static void main(String[] args) {
      Queue<Integer> queue = new Queue<>(); // use enqueue method
      queue.enqueue(-1);
      queue.print();
      queue.enqueue(0);
      queue.print();
      queue.enqueue(1);
      queue.print();
      queue.enqueue(5);
      queue.print();

      // remove objects from queue
      boolean continueLoop = true;

      while (continueLoop) {
         try {
            int removedItem = queue.dequeue(); // remove head element
            System.out.printf("%n%d dequeued%n", removedItem);
            queue.print();
         }
         catch (NoSuchElementException noSuchElementException) {
            continueLoop = false;
            noSuchElementException.printStackTrace();
         }
      }
   }
}
```

```
The queue is: -1
The queue is: -1 0
The queue is: -1 0 1
The queue is: -1 0 1 5
-1 dequeued
The queue is: 0 1 5
0 dequeued
The queue is: 1 5
1 dequeued
The queue is: 5
5 dequeued
Empty queue
java.util.NoSuchElementException: queue is empty
   at com.deitel.datastructures.List.removeFromFront(List.java:68)
   at com.deitel.datastructures.Queue.dequeue(Queue.java:18)
   at QueueTest.main(QueueTest.java:25)
```

图 21.12 | 类 QueueTest。（第 2 部分，共 2 部分。）

## 21.7 树

列表、栈和队列是线性数据结构（即序列）。树是一种具有特殊属性的非线性二维数据结构。树节点包含两个或多个链接。本节讨论二叉树（图 21.13），其节点各包含两个链接（其中一个或两个可能为 null）。根节点是树中的第一个节点。根节点中的每个链接都引用一个子节点。左子节点是左子树中的第一个节点（也称为左子树的根节点），右子节点是右子树中的第一个节点（也称为右子树的根节点）。特定节点的子节点称为兄弟节点。没有子节点的节点称为叶子节点。计算机科学家通常从根节点向下绘制树——这与大多数树在自然界中生长的方式相反。在我们的示例中，我们创建一种称为二叉搜索树的特殊二叉树。这样的树（没有重复的节点值）具有以下特征：任何左子树中的值都小于该子树父节点的值，任何右子树中的值都

