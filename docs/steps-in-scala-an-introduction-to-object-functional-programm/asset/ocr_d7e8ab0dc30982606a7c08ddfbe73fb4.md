By design there can be at most three <author> elements. The XML content will be loaded with the following command

```
var library = XML.loadFile("library.xml")
```

whereas it must be stored in the following array:

```
var books : List[Array[Any]] = Nil
```

Write the code that "populates" array books.

The definition of class Table is not really flexible. As it stands one cannot easily add or remove rows. So, we cannot easily transform our XML viewer into an XML editor. In order to be able to add/delete rows we need to be able to pass an ArrayBuffer instead of an Array. Roughly, an ArrayBuffer is an array which can grow. The following interaction with the language interpreter shows the basic capabilities of ArrayBuffers (the output has been truncated for typographic reasons):

```
scala> import scala.collection.mutable._
import scala.collection.mutable._

scala> var A = new ArrayBuffer[Int]
A: scala.collection.mutable.ArrayBuffer[Int] = ArrayBuffer()

scala> A += 2 //append element

scala> A += 3

scala> A
res2: ArrayBuffer[Int] = ArrayBuffer(2, 3)

scala> A.+:(1) //prepend element
scala> A
res2: ArrayBuffer[Int] = ArrayBuffer(1, 2, 3)

scala> A.remove(2) //remove element
res5: Int = 3

scala> A
res2: ArrayBuffer[Int] = ArrayBuffer(1, 2)
```

Alternatively, one could define a new table model. In general, the correct manipulation of tables demands a good knowledge of javax.swing.JTable, something