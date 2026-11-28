program. Assume that α denotes a generic type. Then {{α}} will denote its erasure. In particular, this mapping from generic types to nongeneric types is defined as follows.

+   - The erasure of an abstract type is the erasure of its upper bound.
+   - The erasure of `Array[α]` is `Array[{α}]`.
+   - The erasure of every other parameterized type `α[β, ..., ζ]` is `{α}`.
+   - The erasure of `α with ζ₁ ... with ζₙ { ... }` is `{α}`.
+   - The erasure of `α forSome { Ξ }` is `{α}`.

Scala provides a method to reify types that is based on *manifests*. To use this feature, one has to add an implicit parameter of type `scala.reflect.Manifest[α]`, where α is a generic type that appears in the method definition and which is supposed to be reified. For example, here is a trivial use of this technique:

```
scala> def name[α](implicit m: scala.reflect.Manifest[α]) =
     |   m.toString
name: [α](implicit scala.reflect.Manifest[α])java.lang.String

scala> name[Int=>Int]
res0: java.lang.String = scala.Function1[int, int]
```

In addition, one can use method erasure that returns an object that corresponds to the run time erasure of the Scala type represented by the manifest:

```
scala> def etype[α](implicit m: scala.reflect.Manifest[α]) =
     |   m.erasure
etype: [α](implicit scala.reflect.Manifest[T])java.lang.Class[_]

scala> etype[Int=>Int]
res1: java.lang.Class[_] = interface scala.Function1
```

Also, the operators `<:<` and `>:` can be used to test whether the type represented by the manifest on the left of the operator is a subtype/supertype of the type represented by the manifest on the right of the operator.

# 3.7 Nominal and structural typing

Instead of giving a formal description of nominal and structural typing, let us show their differences with a simple example. Consider the following two class definitions: