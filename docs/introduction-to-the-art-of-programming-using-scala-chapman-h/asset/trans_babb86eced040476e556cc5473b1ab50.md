

为了利用链表的功能，代码将实现 Buffer 特性。为了简化，它将假设固定的记录大小。该类保持一个 RandomAccessFile 以及用于存储当前 head、tail、length 和 first free position 的变量。这些变量不会被直接访问。相反，有用于获取和设置每个变量的方法。Setter 包含代码，用于定位到文件开头的适当部分并将新值写入文件。这样，变量和文件内容应始终一致。还有一个方法用于获取新节点的位置。如果没有空闲节点，它返回文件末尾。否则，它将返回第一个空闲节点，但在此之前，它会跳转到该节点，读取其 next 引用，并将其存储为新的 firstFree。

```scala
package scalabook.adt
import collection.mutable
import java.io.{File, DataOutput, DataInput, RandomAccessFile}
class FixedRecordList[A](
file:File,
reader:DataInput => A,
writer:(DataOutput, A) => Unit) extends mutable.Buffer[A] {
private val raf = new RandomAccessFile(file,"rw")
private var (localHead,localTail,localLen,localFirstFree) = {
if(raf.length()>>>3>=8) {
raf.seek(0)
val h = raf.readLong()
val t = raf.readLong()
val l = raf.readLong()
val f = raf.readLong()
(h,t,l,f)
} else {
raf.seek(0)
raf.writeLong(-1)
raf.writeLong(-1)
raf.writeLong(0)
raf.writeLong(-1)
raf.writeLong(-1)
(-1L,-1L,0L,-1L)
}
}
private def head:Long = localHead
private def head_=(h:Long) {
raf.seek(0)
raf.writeLong(h)
localHead = h
}
private def length_=(len:Long) {
raf.seek(8+2)
raf.writeLong(len)
localLen = len
}
private def tail:Long = localTail
private def ltail(_t:Long) {
raf.seek(8)
raf.writeLong(t)
localTail = t
}
private def firstFree:Long = localFirstFree
private def firstFree(ff:Long) {
raf.seek(3*8)
raf.writeLong(ff)
localFirstFree = ff
}
private def newNodePosition:Long = if(firstFree == -1L) raf.length() else {
val ff = firstFree
raf.seek(ff)
firstFree = raf.readLong()
ff
}
def :+(elem:A) = {
val npos = newNodePosition
raf.seek(npos)
raf.writeLong(-1L)
writer(raf,elem)
if(head == -1L) {
head = npos
} else {
raf.seek(tail)
raf.writeLong(npos)
}
ltail = npos
length += 1
this
}
def +:(elem:A) = {
val npos = newNodePosition
raf.seek(npos)
raf.writeLong(head)
writer(raf,elem)
head = npos
if(tail == -1L) ltail = npos
length += 1
this
}
def apply(n:Int):A = {
if(n >= length) throw new IllegalArgumentException("Requested index "+n+
" of "+length)
var i = 0
var pos = head
while(i<n) {
raf.seek(pos)
pos = raf.readLong()
i += 1
}
reader(raf)
}
def clear() {
raf.seek(0)
raf.writeLong(localFirstFree)
localFirstFree = head
head = -1
ltail = -1
length = 0
}
def insertAll(n:Int, elems:Traversable[A]) {
if(n > length) throw new IllegalArgumentException("Insert at index "+n+
" of > length")
var i = 0
var (prev,next) = if(n==0) (-1L,head) else {
var pp,nn = (head,-1L)
while(i<n) {
raf.seek(pp)
if(i<n-1) pp = raf.readLong()
else nn = raf.readLong()
i += 1
}
(pp,nn)
}
if(prev != -1L) raf.seek(prev)
for(elem <- elems) {
val npos = newNodePosition
if(prev == -1L) {
head = npos
prev = npos
} else raf.writeLong(npos)
raf.seek(npos+8)
writer(raf,elem)
raf.seek(npos)
}
if(next == -1L) ltail = raf.getFilePointer()
raf.writeLong(next)
length += elems.size
}
def iterator = new Iterator[A] {
var pos = head
def hasNext = head > -1L
def next = {
raf.seek(pos)
pos = raf.readLong()
reader(raf)
}
}
def length:Int = localLen.toInt
def remove(n:Int):A = {
if(n >= length) throw new IllegalArgumentException("Remove index "+n+
" of "+length)
var i = 0
var pos = head
var last,next = -1L
while(i<n) {
raf.seek(pos)
if(i==n) {
next = raf.readLong()
} else {
last = pos
pos = raf.readLong()
}
i += 1
}
val ret = reader(raf)
if(last == -1L) {
head = next
} else {
raf.seek(last)
raf.writeLong(next)
}
if(pos == tail) {
ltail = last
}
length -= 1
ret
}
def update(n:Int, elem:A) {
if(n >= length) throw new IllegalArgumentException("Updating index "+n+
" of "+length)
var i = 0
var pos = head
while(i<n) {
raf.seek(pos)
pos = raf.readLong()
i += 1
}
writer(raf,elem)
}
def close() = raf.close()
}
```

浏览这段代码，你会注意到有许多地方调用了 seek，随后跟着 readLong 或 writeLong。这是因为每个节点的前八个字节用于存储下一个值的位置。

与普通链表一样，这段代码有不少 while 循环用于遍历列表并计数。它还带有处理 head 和 tail 引用的边界情况的开销。这些特殊情况，加上文件访问比访问内存更为冗长

![](img/ac77fa5629f6b6775571d77945ea990e_853_0.png)

图 33.2：B 树的每个节点都可以存储一定数量的记录。记录数量的选择是为了匹配磁盘读写的最佳大小。非叶子节点在开头、结尾以及每个记录之间都有指向子节点的引用。节点中的记录按键排序。此外，子节点中的节点必须具有介于它们所在记录的键之间的键值，或者对于开头和结尾子节点，则是刚好低于和高于的键值。B 树始终是平衡的，查找记录只需很少的磁盘访问，但它们可能会浪费一些空间。

使得这段代码相当长，尽管其长度主要由简短、简单的行组成。我们上面说过，这段代码使用固定记录长度，但没有传入记录长度。这段代码的工作方式不需要知道长度，但如果所有节点都不使用固定长度，它就会失败。固定长度的假设体现在：这段代码假设任何释放的节点都可用于任何新数据。如果不同的数据片段长度不同，这个假设就会失效。要使这段代码支持不同长度的记录，需要做三处更改。首先，每个节点除了 next 引用外，还必须保存以字节为单位的长度。其次，writer 必须使用 ByteArrayOutputStream 调用，就像之前所做的那样。第三，必须将所需的大小传递给 newNodePosition，并且它需要遍历空闲列表，直到找到足够大的节点。如果找不到，它将使用文件末尾，即使已经释放了节点。做这些更改留给读者作为练习。

## B 树

基于文件的链表可以工作，但在很多方面，这是在文件中做事的一种糟糕方式。磁盘读写极其缓慢，尤其是分小块进行时。如果一次读取大块数据，磁盘工作会好得多。这段代码中的所有查找，加上随着时间的推移，列表可能会演变成连续节点在文件中相距很远，这会导致性能非常差，并且很可能使其在大多数应用中无法使用。

为了应对磁盘访问的特殊要求，已经开发出某些专门设计的数据结构，用于一次性访问大块数据并尽量减少此类访问次数。其中最简单的结构之一是 B 树，最初于 1972 年描述。[3] B 树是二叉搜索树（BST）思想的扩展。为了使其对磁盘访问更高效，每个节点可以存储多个记录，对于非叶子节点，除了针对较小和较大的键外，还有子节点位于每个记录之间。图 33.2 显示了一个 B 树示例。

与普通 BST 不同，B 树始终是平衡的。此外，新节点被添加到树的更高位置，而不是叶子节点。默认情况下，新记录被添加到叶子节点中。

