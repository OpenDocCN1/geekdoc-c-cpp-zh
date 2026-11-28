the idea behind Traversable, which is the provision of the foreach method. Why not encode it directly?

```
package scalabook.iter
```

```
trait TraversableProvider[T] {
 def foreach(start: T, f: T => Unit): Unit
}
```

What the above programming interface says is, give me a node and I will process all of its children using function f. This is closer to the very spirit of Traversable.

A TraversableProvider for plain Java Files is

```
package scalabook.iter
```

```
object FileTraversableProvider
extends TraversableProvider[File] {
 def foreach(start: File, f: (File) => Unit) {
 start.listFiles match {
 case null =>
 case array =>
 array.foreach(f)
 }
 }
}
```

and one for a virtual file is

```
package scalabook.iter
```

```
class VFileTraversableProvider[T <: VFile[T]]
extends TraversableProvider[T] {
 def foreach(start: T, f: (T) => Unit) =
 start.children.foreach(f)
}
```

Pre-order depth-first traversal The implementation of a pre-order depth-first traversal is shown in Figure 11.11. The most interesting part is

```
provider.foreach(start, foreach(_, f))
```

where we recursively call TraversableProvider's foreach method.