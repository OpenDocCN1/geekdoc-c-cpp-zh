The implicit parameter is used to describe the ordering of αs. Thus, the following commands give the expected results because for many simple types there is a predefined method orderer:

```
val L = List(3,9,5,7,4,1,2,6)
val L2 = isort[Int](L)
```

After executing these two commands, list L2 will contain the elements of list L sorted in ascending order. As a second example, let us see how we can implement bubble sort. First, we need to define the following function:

```
def step[α](x: α, y: Option[Tuple2[α,List[α]]])
    (implicit orderer: α => Ordered[α]) :
    Option[Tuple2[α,List[α]]] =
    y match {
      case None => Some((x,Nil))
      case Some((z,zs)) => if (x < z)
        Some(x,z::zs)
      else
        Some((z,x::zs))
    }
```

Function bubble is the one that places an element in the proper position:

```
def bubble[α](l: List[α])
    (implicit orderer: α => Ordered[α]) :
    Option[Tuple2[α,List[α]]] =
    foldL(step[α])(None)(l)
```

Function bsort can be used to sort a list using the bubble sort algorithm:

```
def bsort[α](l: List[α])
    (implicit orderer: α => Ordered[α]) : List[α] =
    unfoldL(bubble[α])(l)
```

The following command creates a new list that contains the elements of list L sorted using bubble sort:

```
var L3 = bsort[Int](L)
```

As noted above, if we compose the fold and the unfold functions, we get a hylomorphism. A simple example of a hylomorphism is given by a function that computes