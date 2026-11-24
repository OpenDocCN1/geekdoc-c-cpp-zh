

其中一些类即使没有名称提供的提示，也显然是抽象的。这些类为其子类实现了通用属性和行为。继承树边缘的类是具体的，因此可以实例化。还要注意，某些类（例如 `LinkedList`）实现了多个接口。因此，链表既可以表现为列表，也可以表现为队列。例如，以下代码段声明了字符串列表、浮点数队列和字符列表的变量。代码还将每个变量初始化为新的列表对象。前两个是链表，第三个是数组列表。

```
List<String>    listOfStrings = new LinkedList<String>();
Queue<Float>    queueOfFloats = new LinkedList<Float>();
List<Character> listOfChars = new ArrayList<Character>();
```

从编译器（或程序员）的角度来看，此代码中的字符串列表和字符列表只是列表。也就是说，可以在两个 `List` 变量上调用相同的方法，即使它们引用的两个列表具有不同的实现和不同的元素类型。但是，由于变量 `queueOfFloats` 已声明为 `Queue<Float>` 类型，它所引用的链表将只响应 Queue 接口中指定的方法。任何其他与该变量一起使用的 `LinkedList` 方法都会被标记为语法错误。因此，通过这些声明，避免了列表对象可能违反队列精神的危险（我们在之前关于 Smalltalk 中继承的讨论中见过这一点）。

相比之下，将 Java `Stack` 类设计为 `Vector` 的子类（`Vector` 实现了 `List` 接口，参见图 5.7）的决定并非最明智。在这种情况下，栈的精神可能会被违反，因为程序员可能会在其上使用任何列表操作。

为了弥补 Java 中的这一设计缺陷，让我们开发一种名为 `LinkedStack` 的新栈类。这种栈实现将表现得像一个纯粹、受限的栈，但也允许用户在栈上运行一些 Java 的 `Collection` 方法。我们的新类将包括标准栈方法 push、pop 和 peek，以及 `Collection` 方法 size、add 和 `iterator`。通过将 `LinkedStack` 定义为 `AbstractCollection` 类的子类，我们将免费获得大量额外行为。图 5.8 显示了我们提出的子框架图。

![](img/85124354cf8e5cf8b578cdba2a298d9b_176_0.png)

图 5.8 将 LinkedStack 添加到集合框架中

我们的 LinkedStack 实现与 Smalltalk 中的 LinkedQueue 类非常相似。我们使用单链节点序列来保存元素，并带有一个名为 top 的单个外部指针，指向第一个节点。一个名为 size 的整数用于跟踪元素数量，是唯一的其他实例变量。Node 类不是在外部定义的，而是作为 LinkedStack 类中的私有内部类嵌套。我们暂时推迟栈迭代器的开发。以下是基本 LinkedStack 类的代码：

```
import java.util.AbstractCollection;
import java.util.Iterator;

public class LinkedStack<E> extends AbstractCollection<E>{

// Constructor
public LinkedStack(){
top = null;
size = 0;
}

public E peek(){
return top.data;
}

public E pop(){
E data = top.data;
top = top.next;
size -= 1;
return data;
}

public void push(E data){
top = new Node<E>(data, top);
size += 1;
}

// The next three methods are required by AbstractCollection
public boolean add(E data){
push(data);
return true;
}

public int size(){
return size;
}

// Just a stub for now; will be completed shortly
public Iterator<E> iterator(){
    return null;
}

// Instance variables for LinkedStack
private Node<E> top;
private int size;
// Node class for LinkedStack
private class Node<E>{
    // Constructor for Node
    private Node(E data, Node<E> next){
        this.data = data;
        this.next = next;
    }

    // Instance variables for Node
    private E data;
    private Node<E> next;
}
}
```

LinkedStack 类的头部在 LinkedStack 和 AbstractCollection 之后都包含类型变量表示法 <E>（稍后将解释，迭代器方法的返回类型为 Iterator<E>）。嵌套的 Node 类对元素类型使用相同的表示法。同样，变量声明中所有 Node 类型的使用都必须包含相同的表示法。类型变量 E 在变量和参数声明以及方法返回类型的元素类型中直接使用，不带尖括号。

嵌套的 Node 类定义为私有，因为 LinkedStack 外部的类不需要使用它。其构造函数和实例变量也定义为私有。Node 类不包含其 data 和 next 字段的访问器或修改器方法；它旨在作为一个简单的容器类，其字段可以在 LinkedStack 实现中使用点表示法安全地直接引用。因此，Node 仅包含一个构造函数和两个实例变量。Node 类是递归的；其一个实例变量（指向下一个节点的引用）也是 Node<E> 类型。Java 没有显式指针类型，因此链接始终作为引用实现。null 值（表示空链接）可以分配给任何引用类型的变量。

在开发 LinkedStack 的迭代器方法之前，必须先说几句关于 Java 迭代器的话。iterator 方法是 java.util.Iterable 接口中指定的唯一方法。在集合对象上运行时，此方法返回一个新的 Iterator 类型对象。集合对象也称为迭代器对象的后备存储。例如，可以创建一个字符串 LinkedStack，然后在其上打开一个迭代器对象，如下所示：

```
LinkedStack<String> stack = new LinkedStack<String>();
Iterator<String> iter = stack.iterator();
```

栈和迭代器对象之间的关系如图 5.9 所示。

![](img/85124354cf8e5cf8b578cdba2a298d9b_179_0.png)

图 5.9 在栈对象上打开的迭代器

请注意，Iterator 类型也针对与其后备存储相同的元素类型进行参数化。

Iterator 类型是一个接口，指定了以下代码段中显示的三个方法：

```
public interface Iterator<E>{
    public boolean hasNext(); // True if more elements, false otherwise
    public E next(); // Returns the current element and advances
    public void remove(); // Removes the current element from the store
}
```

回到我们之前的代码段，其中我们创建了一个名为 iter 的迭代器对象，我们可以在 while 循环中使用 Iterator 方法 hasNext 和 next 来访问迭代器后备存储（链式栈）中的每个元素。下一个代码段只是打印这些元素：

```
while (iter.hasNext())
    System.out.println(iter.next());
```

Java 的增强 for 循环是刚才所示的基于迭代器的 while 循环的语法糖。尽管下一个代码段似乎在遍历栈，但实际上使用迭代器和 while 循环的代码在幕后工作：

```
for (String s : stack)
    System.out.println(s);
```

使用增强 for 循环的唯一先决条件是集合类实现 Iterable 接口，并且还实现一个 Iterator 方法。

要实现迭代器方法，LinkedStack 类必须定义并实例化一个实现 Iterator 接口的类。我们将此类命名为 StackIterator，并在 iterator 方法中实例化它，如下所示：

```
public Iterator<E> iterator(){
    return new StackIterator<E>(top);
}
```

请注意，StackIterator 对象在创建时会接收栈顶的引用作为参数。

StackIterator 类是另一个嵌套的私有类。它维护一个名为 probe 的单个实例变量，该变量将用于访问栈链式结构中的每个节点。此变量是

