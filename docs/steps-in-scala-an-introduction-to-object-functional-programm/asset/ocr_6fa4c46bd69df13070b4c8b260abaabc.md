# On notation

In order to study the expression problem in a consistent manner and follow the several examples with relative ease, we have made a few decisions on notation. First, as already described previously, there is a slight departure from standard Visitor nomenclature: we use perform instead of accept and computeX instead of visitX for some X representing a data type. Also, we name all data types with a D suffix: BaseD, NumD and so on. Finally, we name all of our operation types, that is Visitors, with an Op suffix in their names: BaseOp, EvalOp and so on.

Having this consistent notation, any code snippet can be mentally partitioned to its semantic parts rather quickly, without having to resort to the accompanying text right away. Also, we have kept the data naming the same for both the data-centric and the operation-centric approaches. Obviously, looking at the methods supported by BaseD, namely eval in the data-centric approach and perform in the operation-centric approach respectively, reveals the nature of the approach.

# 12.3 Data-centric approach with subclassing

We have mentioned that the data-centric approach does not work well with new operations because it needs modification of existing source code. Yet, the object-oriented way encourages the idea that new behavior can be added via subclassing, so we will try and see how far we can go with typical inheritance relationships. Let us encode the repr operation

```
trait ReprD extends BaseD {
    def repr: String
}
```

and immediately subclass our expressions to take advantage of it:

```
class ReprNumD(value: Int) extends NumD(value) with ReprD {
    def repr = value.toString
}
```

```
class ReprPlusD(a: ReprD, b: ReprD) extends Plus(a, b)
    with ReprD {
    def repr = a.repr + " + " + b.repr
}
```

A problem with this approach can be seen right away by noticing the constructor signature of ReprPlusD: its arguments are not just instances of BaseD but must be instances of the more specific type ReprD. This means that any BaseD instance