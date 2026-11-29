

```csharp
throw new EmptyListException(name);
}

object removeItem = firstNode.Data; // retrieve data

// reset firstNode and lastNode references
if (firstNode == lastNode)
    firstNode = lastNode = null;

else
{
    firstNode = firstNode.Next;
}

return removeItem; // return removed data
}

// remove last node from List
public object RemoveFromBack()
{
if (IsEmpty())
{
    throw new EmptyListException(name);
}

object removeItem = lastNode.Data; // retrieve data

// reset firstNode and lastNode references
if (firstNode == lastNode)
    firstNode = lastNode = null;

else
{
    ListNode current = firstNode;

    // loop while current.Next is not lastNode
    while (current.Next != lastNode)
        current = current.Next; // move to next node
    }

    // current is new lastNode
    lastNode = current;
    current.Next = null;
}

return removeItem; // return removed data
}

// return true if List is empty
public bool IsEmpty()
{
    return firstNode == null;
}

// output List contents
public void Display()
{
    if (IsEmpty())
    {
        Console.WriteLine($"Empty {name}");
    }
    else
    {
        Console.WriteLine($"The {name} is: ");

        ListNode current = firstNode;

        // output current node data while not at end of list
        while (current != null)
        {
            Console.Write($"{current.Data} ");
            current = current.Next;
        }

        Console.WriteLine("\n");
    }
}

// class EmptyListException declaration
public class EmptyListException : Exception
{
    // parameterless constructor
    public EmptyListException() : base("The list is empty") { }

    // one-parameter constructor
    public EmptyListException(string name)
        : base($"The {name} is empty") { }

    // two-parameter constructor
    public EmptyListException(string exception, Exception inner)
        : base(exception, inner) { }
}
```

## 图 19.4 | ListNode 和 EmptyListException 类声明。（第 4 部分，共 4 部分。）

### 类 ListNode

每个 List 中都封装了一个 ListNode 对象的链表。类 ListNode（图 19.4，第 8–27 行）包含两个属性——Data 和 Next。Data 可以引用任何对象。[注：通常，数据结构只能包含一种类型的数据，或包含从某个基类型派生的任何类型的数据。] 在此示例中，我们使用从 object 派生的各种类型的数据，以演示我们的 List 可以存储任何类型的数据——通常，数据结构的元素都是同一种类型。Next 存储指向链表中下一个 ListNode 对象的引用。ListNode 构造函数（第 18 行和第 22–26 行）使我们能够初始化一个 ListNode，该节点将分别放置在 List 的末尾或 List 中特定 ListNode 之前。ListNode 不是公共类，因为只有类 List 需要操作 ListNodes。

### 类 List

类 List（第 30–161 行）包含私有实例变量 firstNode 和 lastNode——分别引用 List 中的第一个和最后一个 ListNode。构造函数（第 37–41 行和第 44 行）将两个引用都初始化为 null，并使我们能够为输出目的指定 List 的名称。InsertAtFront（第 49–59 行）、InsertAtBack（第 64–74 行）、RemoveFromFront（第 77–97 行）和 RemoveFromBack（第 100–130 行）是类 List 的主要方法。方法 IsEmpty（第 133–136 行）是一个谓词方法——此类方法检查条件并返回 bool 值，而不修改其被调用的对象。在此情况下，该方法确定列表是否为空（即 firstNode 为 null）。（IsEmpty 也可以实现为仅 getter 的属性。）如果列表为空，方法 IsEmpty 返回 true；否则，返回 false。方法 Display（第 139–160 行）显示列表的内容。类 List 的方法的详细讨论将在图 19.5 之后进行。

### 类 EmptyListException

类 EmptyListException（第 164–176 行）定义了一个异常类，我们使用它来指示对空 List 的非法操作。

### 类 ListTest

类 ListTest（图 19.5）使用链表库来创建和操作链表。[注：在包含图 19.5 的项目中，必须添加对包含图 19.4 中类的类库的引用。] 第 11 行创建一个新 List 对象并将其赋给变量 list。第 14–17 行创建要添加到列表的数据。第 20–27 行使用 List 插入方法插入这些值，并使用 List 方法 Display 在每次插入后输出列表的内容。简单类型变量的值在第 20、22 和 24 行被隐式装箱，因为这些行期望对象引用。try 块内的代码（第 32–46 行）通过 List 删除方法移除对象，输出每个移除的对象，并在每次删除后输出列表。如果尝试从空列表中移除对象，第 48–51 行的 catch 将捕获 EmptyListException 并显示错误消息。

```csharp
// Fig. 19.5: ListTest.cs
// Testing class List.
using System;
using LinkedListLibrary;

// class to test List class functionality
class ListTest
{
static void Main()
{
var list = new List(); // create List container

// create data to store in List
bool aBoolean = true;
char aCharacter = '$';
int anInteger = 34567;
string aString = "hello";

// use List insert methods
list.InsertAtFront( aBoolean );
list.Display();
list.InsertAtFront( aCharacter );
list.Display();
list.InsertAtBack( anInteger );
list.Display();
list.InsertAtBack( aString );
list.Display();

// remove data from list and display after each removal
try
{
object removedObject = list.RemoveFromFront();
Console.WriteLine( $"{removedObject} removed" );
list.Display();

removedObject = list.RemoveFromFront();
Console.WriteLine( $"{removedObject} removed" );
list.Display();

removedObject = list.RemoveFromBack();
Console.WriteLine( $"{removedObject} removed" );
list.Display();

removedObject = list.RemoveFromBack();
Console.WriteLine( $"{removedObject} removed" );
list.Display();
}
catch ( EmptyListException emptyListException )
{
Console.Error.WriteLine( $"\n{emptyListException}" );
}
}
}
```

## 图 19.5 | 测试类 List。（第 1 部分，共 3 部分。）

```
The list is: True
The list is: $ True
The list is: $ True 34567
The list is: $ True 34567 hello
$ removed
The list is: True 34567 hello
True removed
The list is: 34567 hello
hello removed
The list is: 34567
34567 removed
Empty List
```

## 图 19.5 | 测试类 List。（第 3 部分，共 3 部分。）

## 方法 InsertAtFront

在接下来的几页中，我们将详细讨论类 List 的每个方法。方法 InsertAtFront（图 19.4，第 49–59 行）在列表前面放置一个新节点。该方法包含三个步骤：

- 1. 调用 IsEmpty 以确定列表是否为空（第 51 行）。
- 2. 如果列表为空，则将 firstNode 和 lastNode 都设置为引用用 insertItem 初始化的新 ListNode（第 53 行）。第 18 行的 ListNode 构造函数调用第 22–26 行的 ListNode 构造函数，该构造函数将属性 Data 设置为引用作为第一个参数传递的对象，并将 Next 属性的引用设置为 null。
- 3. 如果列表不为空，则通过将 firstNode 设置为引用用 insertItem 和 firstNode 初始化的新 ListNode 对象，将新节点“链接”到列表中（第 57 行）。当 ListNode 构造函数（第 22–26 行）执行时，它将属性 Data 设置为引用作为第一个参数传递的对象，并通过将 Next 引用设置为作为第二个参数传递的 ListNode 来执行插入。

在图 19.6 中，部分 (a) 显示了在 InsertAtFront 操作期间（在新节点被链接到列表之前）的列表和新节点。部分 (b) 中的虚线和箭头说明了 InsertAtFront 操作的步骤 3，该步骤使包含 12 的节点成为新的列表前端。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_823_0.png)

## 图 19.6 | InsertAtFront 操作。

