
To take advantage of the functionality of a linked list, the code will implement the Buffer trait. To make things a bit simpler, it will assume a fixed record size. The class keeps a single RandomAccessFile as well as variable to store the current head, tail, length, and first free position. These variables are not directly accessed. Instead, there are methods for getting and setting each. The setters include code that seeks to the proper part of the beginning of the file and writes the new value to the file. This way the variables and the contents of the file should always agree. There is also a method to get the position of a new node. If there are no free nodes, it returns the end of the file. Otherwise it will return the first free node, but before doing that it jumps to the node, reads its next reference, and stores that as the new firstFree.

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

Going through this code, you will notice that there are many places that have a call to seek followed by either a readLong or a writeLong. This is because the first eight bytes in each node are used to store the position of the next value.

As with a normal linked list, this code has quite a few while loops that run through the list counting. It also has the overhead of boundary cases that deal with the head and tail references. Those special cases, combined with the fact that file access is more verbose

![](img/ac77fa5629f6b6775571d77945ea990e_853_0.png)

FIGURE 33.2: The nodes of a B-tree can each store a certain number of records. The number of records is selected to match an optimal size for disk reads and writes. Non-leaf nodes have references to children at the beginning, end, and between each record. The records in a node are sorted by a key. In addition, the nodes in children have to have key values that fall between the keys of the records they are between, or just below and above for the beginning and end children. B-trees are always balanced and require few disk accesses to find a record, but they do potentially waste some space.

than accessing memory makes this code fairly long though the length is largely made up of short, simple lines. We stated above that this code uses a fixed record length, but there is no record length passed in. The way this code works, it does not have to know the length, but it will fail if a fixed length is not used for all nodes. The assumption of a fixed length is made in the fact that this code assumes that any freed node can be used for any new data. This assumption breaks down if different pieces of data have different lengths. To make this code work with different length records requires three changes. First, each node must keep a length in bytes in addition to the next reference. Second, the writer must be called using a ByteArrayOutputStream as was done earlier. Third, the newNodePosition must be passed the size that is required and it will have to walk the free list until it finds a node that is big enough. If none are found, it will use the end of the file, even when nodes have been made free. Making these alternations is left as an exercise for the reader.

## B-Trees

The file-based linked list works, but it is, in many ways, a horrible way to do things in a file. Disk reads and writes are extremely slow, especially done in small pieces. Disks work much better if you read a large chunk at a time. All the seeking in this code, and the fact that over time the list is likely to evolve such that consecutive nodes are very distant in the file will cause very poor performance and likely make this unusable for most applications.

To deal with the special requirements of disk access, certain data structures have been developed that are specifically designed to access large chunks of data at a time and to do few such accesses. One of the easiest such structures is the B-tree, which was originally described in 1972. [3] The B-Tree is an extension on the idea of a Binary Search Tree (BST). To make it more efficient for disk access, each node can hold multiple records and for non-leaves, there are children nodes not only for lower and higher keys, but also between each of the records. A sample B-tree is shown in figure 33.2.

Unlike a normal BST, a B-tree is always balanced. In addition, new nodes are added higher up the tree, instead of at the leaves. By default, a new record is added in a leaf.
