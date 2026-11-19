# 33.1.2 Indexed Variable Record Length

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