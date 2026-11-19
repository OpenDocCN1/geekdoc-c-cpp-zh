
### 33.1.2 Indexed Variable Record Length

A bit more work must be done if it is not possible to settle on a single fixed record length. There are a few reasons that you might not run into this. One is that you can not afford to lose any data and you can not put any safe upper boundary on the size of some part of the record. A second is that you can not lose data and the average case is much smaller than the maximum and you either can not or are unwilling to waste the space that you would have to if you used a fixed record length.

In these situations you have to use a variable record length. The problem with this is that you can not simply calculate the position in the file to go and read the nth element. One way to deal with this is to keep a separate index that has fixed length records which gives locations for the variable length record data. We will do this, and to keep things as simple as possible, we will put the index values in a separate file. Here is a sample implementation that is built very much like the fixed record length version except that instead of a record size there is a second file passed in.

```
package scalabook.adt

import collection.mutable
import java.io._

class VariableRecordSeq[A](
  index: File,
  data: File,
  reader: (DataInput => A,
  writer: (DataOutput, A) => Unit) extends mutable.IndexedSeq[A] {

  private val indexFile = new RandomAccessFile(index, "rw")
  private val dataFile = new RandomAccessFile(data, "rw")

  def apply(index: Int): A = {
    indexFile.seek(12 * index)
    val pos = indexFile.readLong()
    dataFile.seek(pos)
    reader(dataFile)
  }

  def update(index: Int, a: A) {
    val baos = new ByteArrayOutputStream()
    val dos = new DataOutputStream(baos)
    writer(dos, a)
    val outData = baos.toByteArray()
    val (pos, len) = if (index < length) {
      indexFile.seek(12 * index)
      val p = indexFile.readLong()
      val l = indexFile.readInt()
      if (baos.size() <= l) (p, l) else (dataFile.length(), outData.length)
    } else (dataFile.length(), outData.length)
    dataFile.seek(pos)
    dataFile.write(outData)
    indexFile.seek(12 * index)
    indexFile.writeLong(pos)
    indexFile.writeInt(len)
  }
}
```

```
def length: Int = (indexFile.length()/12).toInt
```

```
def close() = {
  indexFile.close()
  dataFile.close()
}
```

Using an index file makes the apply method a bit more complex. It starts with a seek in the index file and a read of the position of where the data is in the main data file. That value is then passed to a seek on the data file and the value we want is read from that file. You can see from this code that the index file is basically a fixed record length file with a record length of 12. The value of 12 comes from the fact that we are storing both a Long for the position in the data file and an Int for the length of the data record in that file. Storing the length is not required, but it allows us to make the update a bit more efficient in how it stores things in the data file.

Most of the effort for using variable record length files goes into the update method. When a new value is written to file, if it fits in the space of the old value, it should be written in that same space. If it is a completely new record, or if the new value needs more space than the old one, the easiest way to deal with this is to put it at the end of the data file. These criteria are easy to describe, but they have one significant challenge, you have to know the length of what will be written before it is written to file. What is more, we really do not want to force the user of this class to have to pass in an additional function that calculates the size of a record. To get around to this, the update method makes use of a ByteArrayOutputStream. This is an OutputStream that collects everything that is written to it in an Array[Byte]. This is wrapped in a DataOutputStream and passed to the writer function before anything else is done.

Doing this at the beginning of update allows us to get an array of bytes that we need to write to the data file without having an extra function for size or writing to the real data file. After this a little logic is performed to see if the data can be written over an old value or if it needs to go to the end of the file. If this is a new record, or the length of outData is longer than the length of the space in the data file, it has to be put at the end of the data file and the length is the length of this output. Otherwise it goes at the old location and we use the old length because that is the amount of space we can safely use there.

The update method ends by jumping to the proper location in the data file and writing the array out to file, then jumping to the correct position in the index file and writing the position and length there. This code will work with the same test code as the fixed record length version with only a few changes to readStudent, writeStudent, and the last test. There is no longer a reason to cut data down or pad things in this version. Here is the modified code with a stronger version of the last test to make certain the changing records works.

```
private def readStudent(din: DataInput): StudentRec = {
  val first = din.readUTF()
  val last = din.readUTF()
  val num = din.readInt()
  val grades = List.fill(num)(din.readInt())
  new StudentRec(first,last,grades)
}
```

```
private def writeStudent(dout: DataOutput, s: StudentRec) {
  dout.writeUTF(s.first)
  dout.writeUTF(s.last)
  dout.writeInt(s.grades.length)
  s.grades.foreach(dout.writeInt)
}
```

```
@Test def rewriteStudents {
  val frs = new VariableRecordSeq[StudentRec](iFile, dFile, readStudent,
    writeStudent)
  val students = Array.fill(100)({
    val first = Array.fill(10)(util.Random.nextInt(15))
    (("a"+util.Random.nextInt(26)).toChar, mkString
    val last = Array.fill(10)(util.Random.nextInt(15))
    (("a"+util.Random.nextInt(26)).toChar, mkString
    val grades = List.fill(util.Random.nextInt(5)+6) (60+util.Random.nextInt(40))
    new StudentRec(first,last,grades)
  })
  for(i <- students.indices) frs(i) = students(i)
  assertEquals(students.length, frs.length)
  for(i <- students.indices) assertEquals(students(i),frs(i))
  for(i <- 0 until students.length/2 {
    val index = util.Random.nextInt(students.length)
    student.first = Array.fill(10)(util.Random.nextInt(15))
    (("a"+util.Random.nextInt(26)).toChar, mkString
    val last = Array.fill(10)(util.Random.nextInt(15))
    (("a"+util.Random.nextInt(26)).toChar, mkString
    val grades = List.fill(util.Random.nextInt(5)+6) (60+util.Random.nextInt(40))
    new StudentRec(first,last,grades)
  }
  frs(index) = students(index)
}
for(i <- students.indices) assertEquals(students(i), frs(i))
}
```

Notice that this code uses readUTF and writeUTF. We could not do this with the fixed record length file because the number of bytes it writes to file can vary by size contents, not just length. This freedom to use things that we do not know the exact size of can be quite useful. With a little modification, this class could be changed to work with serializable objects. We do not have strong control over the number of bytes written when an object is serialized, but using this approach that is not a problem.

This code does have a weakness though. Every time you update a record with a longer record, the old position in the data file becomes wasted space. Nothing will ever be written there again. Over time, this wasted space can build up and become problematic. To get around that weakness, you can add another method that will build a new data file without the gaps and get rid of the old one. This is left as an exercise for the reader.

## 33.2 Linked Structures in Files

The two file-backed sequences that we just wrote behave like arrays. They have fast direct access, but trying to delete from or insert to any location other than the middle will

| head | tail | length | first free | next | data | next | data | ... |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Long | Long | Long | Long | Long | record length | Long | record length | |

FIGURE 33.1: The binary file holding the linked list has the following format. The beginning of the file is a header with four values written as Longs. They are the position of the head node, the position of the tail node, the number of nodes, and the position of the first free node.

be very inefficient. This discussion should remind you of a similar one in chapter 25 that motivated our initial creation of a linked list. We now want to do that same thing, but in a file. That way we can have the benefits of data retention between runs and large data sets along with the ability for inserts and deletes.

When we built the linked list in memory, the links were created by references from one node to another. The nature of those references is not explicit in Scala. However, it is likely that they are stored as addresses in memory. Languages like C and C++ explicitly expose that detail in the form of constructs called pointers. A pointer stores an address in memory, and allows mathematical operations on it that move the pointer forward or backward through the memory. The languages that expose pointers are, in many ways, ideal for binary files and random access. This is because they allow direct copies of memory to and from a disk. For most values, this is ideal and highly efficient. It does not work at all for pointers. Pointers are attached to memory and do not have meaning when they are separated from the memory of the execution of the program. The addresses of values will change from one run of a program to another and there is no simple way to go from an address in memory to another location in a file to recover the meaning of the link. For this reason, pointers have to be replaced with something that keeps a meaning in the file. The same is true of references.

Whether it is referred to as a pointer or a reference, the equivalent in a file is a position or something roughly equivalent to it. Either one would be stored as an integer value. If it were a true position in the file, it should probably be stored as a Long.

There is another detail when doing a linked list, or other linked structure, that we were able to ignore when working in memory, but which becomes fairly significant when we are responsible for dealing with things on our own in a file. The detail is what to do about space in the file that was part of a node that has been deleted. A very sloppy implementation could ignore this and always add new records to the end of the file. Such an implementation would require an extra function to compact the file that would need to be called fairly often. A much more efficient approach is to keep track of those places in the file using a separate linked list that we will call the “free list”. The name comes from the fact that it is a linked list of nodes that are free to be used again.

Putting an array into a file is quite straightforward. That is why the code for the fixed record length sequence was so simple. Doing the same for a linked list requires a bit more planning as the linked list needs to keep track of certain information. Think back to our singly-linked list implementation in chapter 25 and the values it stored. It included a head reference, a tail reference, and a length. Our file version will need those as well as the head of the free list. These values will be written at the front of the file. After that will be the nodes, each having a next position at the beginning. This format is drawn out in figure 33.1.
