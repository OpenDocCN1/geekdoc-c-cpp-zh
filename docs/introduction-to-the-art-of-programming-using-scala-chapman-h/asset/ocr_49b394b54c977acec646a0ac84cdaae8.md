However, when we say that code must work with a type parameter, such as `A`, Scala has to make sure that it would work for any allowable `A`. Since there are no restrictions on this, that means that it must comply to the requirements of type `Any`.

One way to get around this is to put bounds on what we allow for type `A`. We'll see how to do that in the next section. For now we will look at an alternate approach. Instead of assuming the type will work with a particular method, like `<`, we will pass in an extra argument that is a function that plays the role of `<`. We'll call this function `lt`, short for less than.

```
object Sorts {
  def bubbleSort[A](a: Array[A])(lt: (A, A) => Boolean) {
    for(i <- 0 until a.length) {
      for(j <- 0 until a.length-1-i) {
        if(lt(a(j+1), a(j))) {
          val tmp = a(j)
          a(j) = a(j+1)
          a(j+1) = tmp
        }
      }
    }
  }
}
```

This now provides us with a sort that can work for any type that we want, as long as we can define a function that represents less than for that type. As with the `combine` method, this works best if we curry the call to take two separate argument lists. If you load that into the REPL we can see it work like this.

```
scala> val rints = Array.fill(10)(util.Random.nextInt(30))
rints: Array[Int] = Array(29, 19, 15, 6, 14, 25, 1, 18, 10, 22)

scala> Sorts.bubbleSort(rints)(_<_)

scala> rints
res2: Array[Int] = Array(1, 6, 10, 14, 15, 18, 19, 22, 25, 29)
```

```
scala> val dints = Array.fill(10)(math.random)
dints: Array[Double] = Array(0.10838467739932095, 0.21220415385228875,
  0.8450116758012296, 0.5919780357660742, 0.9652457489710996,
  0.9401962629233988, 0.08314463374943748, 0.1502193866199757,
  0.7017577117339538, 0.9599077921736453)

scala> Sorts.bubbleSort(dints)(_<_)

scala> dints
res4: Array[Double] = Array(0.03814463374943748, 0.10388467739932095,
  0.1502193866199757, 0.21220415385228875, 0.5919780357660742,
  0.7017577117339538, 0.8450116758012296, 0.9401962629233988,
  0.9599077921736453, 0.9652457489710996)
```

Here the same method has been used to sort both `Int`s and `Double`s. Note that the `Array.fill` method is also curried. We first learned about that technique when we were learning about `fill` and `tabulate`.

You will often see this tabulate of sorting done using a function that returns an `Int` instead of a `Boolean`. When you need to know if two values are possibly equal in addition to being