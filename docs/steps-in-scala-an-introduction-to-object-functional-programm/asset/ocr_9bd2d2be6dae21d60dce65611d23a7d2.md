# 11.2 Iterating the hierarchy

```
```scala
import scalabook.file.VFile

implicit def vfileAsIterableNode[T <: VFile[T]]
    (f: T): IterableNode[T] =
  new IterableNode[T] {
    def childrenNodes =
      f.children.map(vfileAsIterableNode[T])
  }
}
```
```

Beware that this power comes with a price, as having too many implicits in scope can render the code not only less understandable but also incorrect.

We also use the implicit in its own definition, in order for the children to come out with the proper type. The `Iterable[T]` returned from method `children` of `VFile[T]` must be changed to `IterableNode[T]` but that is exactly what the implicit does, so we reused it as a normal method.

# Subtle type inferring issues

Note that in this direct usage of the implicit method, we must specifically annotate the call with type T, writing `vfileAsIterableNode[T]` instead of `vfileAsIterableNode`.^2 Actually, in the latter case the compiler will complain with something like:

```
```
IterableNode.scala:25: type mismatch;
 found   : IterableNode[T(in method vfileAsIterableNode)]
 required: IterableNode[(some other)T(in method vfileAsIterableNode)]
   f.children.map(vfileAsIterableNode)
                 ^
```
```

As the error message suggests, two type parameters with the same name T cannot be unified by the type inference procedure inside the Scala compiler, that is they cannot be proved to be the same type. Let us help the situation in understanding the error, first by avoiding the type parameter name clash. We introduce an auxiliary method

```
```scala
// object IterableNode
def auxiliary[S <: VFile[S]](f: S) = vfileAsIterableNode(f)
```
```

2 The code compiles with a more verbose version as well: `f.children.map[IterableNode[T]](...)`.