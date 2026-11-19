

```
assertEquals(20, list(0))
assertEquals(10, list(1))
}
```

```
@Test def appendTwoB {
  list.insert(0,10)
  list.insert(1,20)
  assertEquals(20, list(0))
  assertEquals(10, list(1))
}
```

```
@Test def appendTwoUpdate {
  list.insert(0,10)
  list.insert(0,20)
  list(0)+=8
  list(1)+=8
  assertEquals(5, list(0))
  assertEquals(8, list(1))
}
```

```
@Test def appendRemove {
  list.insert(0,5)
  list.insert(1,10)
  list.insert(2,15)
  list.insert(3,20)
  assertEquals(5, list(0))
  assertEquals(10, list(1))
  assertEquals(15, list(2))
  assertEquals(20, list(3))
  list.remove(2)
  assertEquals(5, list(0))
  assertEquals(10, list(1))
  assertEquals(20, list(2))
  list.remove(0)
  assertEquals(10, list(0))
  assertEquals(20, list(1))
}
```

正如你在本文中应该已经习惯的那样，这里展示的测试实际上不足以让我们对代码充满信心。有一个被遗漏的测试，对于像这样的集合来说尤其重要，即向列表中添加元素、使用 remove 将其完全清空，然后再次开始添加的测试。此类边界情况是集合中错误的特别常见来源。

## 25.4.1 实现 mutable.Buffer

前一个链表示例极其简化，缺乏使集合真正有用所需的许多功能。无需付出太多额外努力即可获得显著更多功能的一种方法是，构建在 Scala 库提供的集合包所奠定的基础之上。对于可变链表，明显的基础类型选择是 mutable.Buffer 类型。

如果你查看应用程序编程接口（API），会发现 mutable.Buffer 将以下九个方法列为抽象方法。

```
def +=(elem: A): Buffer.this.type
def +=:(elem: A): Buffer.this.type
def apply(n: Int): A
def clear(): Unit
def insertAll(n: Int, elems: Traversable[A]): Unit
def iterator: Iterator[A]
def length: Int
def remove(n: Int): A
def update(n: Int, newelem: A): Unit
```

这意味着，如果我们想要扩展 mutable.Buffer 类型，就必须实现这九个方法。这样做的回报是，mutable.Buffer 中包含的大量其他方法将自动为我们工作。之所以会这样，是因为那些其他方法是基于那九个抽象方法实现的。所以，付出九个方法的代价，你就能得到许多、许多其他方法。

以下代码展示了这样一个类的实现。此实现会同时跟踪列表的头部和尾部。它们被称为 hd 和 tl，以免与一般 Scala 序列中包含的 head 和 tail 成员冲突。该类还会跟踪一个名为 num 的 Int，以便对 length 的调用和边界检查都能高效完成。

```
package scalabook.adt

import collection.mutable

class MutableSList[A] extends mutable.Buffer[A] {
  private var hd:Node = null
  private var tl:Node = null
  private var num = 0

  private class Node(var data:A,var next:Node)

def +=(elem: A) = {
  if(tl==null) {
    tl = new Node(elem,null)
    hd = tl
  } else {
    tl.next = new Node(elem,null)
    tl = tl.next
  }
  num += 1
  this
}

def +=:(elem: A) = {
  hd = new Node(elem,hd)
  if (tl == null) {
    tl = hd
  }
  num += 1
  this
}

def apply(n: Int): A = {
  if(n < 0 || n>=num) throw new IndexOutOfBoundsException(n+" of "+num)
  var rover = hd
  for(i <- 0 until n) rover = rover.next
  rover.data
}
```

```
def clear() {
hd = null
tl = null
num = 0
}
```

```
def insertAll(n: Int, elems: Traversable[A]) {
if(n<0 || n>num+1) throw new IndexOutOfBoundsException(n+" of "+num)
if(elems.nonEmpty) {
val first = new Node(elems.head,null)
var last = first
num += 1
for(e <- elems.tail) {
last.next = new Node(e,null)
last = last.next
num += 1
}
if(n==0) {
last.next = hd
hd = first
if(tl==null) tl=last
} else {
rover = hd
for(i <- 1 until n) rover = rover.next
last.next = rover.next
rover.next = first
if(last.next==null) tl = last
}
}
}
```

```
def iterator = new Iterator[A] {
var rover = hd
def hasNext = rover!=null
def next:A = {
val ret = rover.data
rover = rover.next
ret
}
}
```

```
def length : Int = num
```

```
def remove(n: Int): A = {
if(n<0 || n>=num) throw new IndexOutOfBoundsException(n+" of "+num)
num -= 1
if(n==0) {
val ret = hd.data
hd = hd.next
if(hd==null) tl = null
ret
} else {
  var rover = hd
  for(i <- 1 until n) rover = rover.next
  var ret = rover.next.data
  rover.next = rover.next.next
  if(rover.next==null) tl = rover
  ret
}
}
```

```
def update(n: Int, newelem: A) {
  if(n<0 || n>=num) throw new IndexOutOfBoundsException(n+" of "+num)
  var rover = hd
  for(i <- 0 until n) rover = rover.next
  rover.data = newelem
}
```

```
override def toString = mkString("MutableSList(", "", ")")
```

公共方法的注释已省略，因为它们将与主 API 中的注释相同。

与前一个列表一样，`insert` 和 `remove` 中都包含用于处理边界情况的特例代码。这些情况是指列表的头部或尾部被修改的情形。这里的特例代码更多，因为包含了对尾部的引用。包含此引用的主要动机是，当我们拥有尾部时，用于向列表追加元素的 `++` 方法是 O(1) 的，并且我们可以预期这将被相当频繁地调用。

## 25.4.2 迭代器

此代码还包含 `iterator` 方法的实现。该方法应该返回一个 `Iterator`，可用于高效地遍历列表。使用带有索引和 `apply` 的循环来遍历链表并不高效。更具体地说，以这种方式遍历链表需要 O(n^2) 次操作。这是因为 `apply` 会遍历整个列表直到请求的索引。因此，第一个请求需要 0 步，但下一个需要 1 步，第三个需要 2 步。这会一直持续到最后一个调用，它需要遍历 n - 1 个链接。这些步骤的总和是 n(n - 1)/2，即 O(n^2)。使用 `Iterator` 为任何外部代码提供了一种以 O(n) 次操作遍历列表元素的方式。如前面所见，`Iterator` 具有名为 `next` 和 `hasNext` 的方法，可让我们遍历元素。这是创建我们自己的 `Iterator` 所需要编写的唯一内容。在我们列表的实现中，它们看起来很像我们用于类内部循环的代码。我们有一个从头部开始的 `rover`。`hasNext` 方法只是检查 `rover` 是否已到达列表末尾的 `null`。`next` 方法将 `rover` 移动到 `rover.next`，并返回 `rover` 之前引用的数据。

### 契合 Scala 集合库

如果你在 REPL 中使用此处展示的可变单链表代码进行一些实验，你会发现，虽然它能正确工作，但有一些行为不太理想。特别是，如果你调用 `map` 或 `filter` 之类的方法，得到的集合将是一个 **ArrayBuffer**。这不是你从 Scala 集合中习惯的行为，因为这些方法倾向于返回它们操作的相同类型。之所以会这样，是因为我们没有编写这些方法，而是依赖 **Buffer** 超类型中的实现来提供它们。**Buffer** 类型默认返回一个 **ArrayBuffer**，因此我们在这里看到的就是这种情况。

如果解决这个问题需要重写所有返回集合的方法，那将大大降低扩展 **Buffer** 特质的好处。Scala 集合库的设计初衷就是不需要这样做，但让这些方法返回不同的类型仍然有些挑战。要使你的集合真正契合主集合库，需要做一些事情。与其仅扩展 **Buffer** 类型，不如我们也扩展 **BufferLike** 类型。**BufferLike** 特质是许多以 **Like** 结尾的特质之一，可用于扩展库。

**BufferLike** 特质接受两个参数。一个是集合的类型，另一个是集合类型。在这里，即 **MutableSList**[A]。第二个类型参数告诉它，对于创建新集合的调用（如 **filter** 和 **map**）应该返回什么。除此之外，事情变得稍微复杂一些。我们需要指定一种构建这些类型的方式。对于我们的代码，这导致继承自 **GenericTraversableTemplate**、创建一个作为 **SeqFactory** 的伴生对象，并让我们的类也继承自 **Builder**。将所有内容整合在一起，更改如下所示。

```
import collection.generic._

class MutableSList[A] extends mutable.Buffer[A]
  with GenericTraversableTemplate[A,MutableSList]
  with mutable.BufferLike[A,MutableSList[A]]

...

override def companion: GenericCompanion[MutableSList] = MutableSList

def result() = this

...
}

object MutableSList extends SeqFactory[MutableSList] {
  implicit def canBuildFrom[A] : CanBuildFrom[MutableSList[_], A,
    MutableSList[A]] =
    new GenericCanBuildFrom[A]

  def newBuilder[A]: mutable.Builder[A, MutableSList[A]] =
    new MutableSList[A]
}
```

这开始涉及 Scala 语言中主要对库编写者重要的方面。由于本书的目标不是将你培养成一名熟练的 Scala 库编写者，因此我们不会在未来的集合中加入这种类型的功能，因为它会模糊你应该学习的概念。

