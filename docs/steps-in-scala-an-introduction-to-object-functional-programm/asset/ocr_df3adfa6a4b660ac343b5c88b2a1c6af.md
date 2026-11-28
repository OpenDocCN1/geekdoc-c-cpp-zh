When defining a new polymorphic type, it is possible to specify its _variance_. More specifically, a plus sign before a type denotes that the type varies covariantly, a minus sign before a type denotes that the type varies contravariantly, and when there is no plus or minus sign, this denotes that the type varies invariantly. An example of a covariant class declaration is the standard Scala class `Tuple2`:

```
case class Tuple2[+T1, +T2](val _1 : T1, val _2 : T2)
extends Product2[T1, T2]
```

Note that `ProductN` is a trait that defines a cartesian product of `N` elements. Also, an example of a contravariant trait definition is the standard Scala trait `Function1`:

```
trait Function1[-T1, +R] extends AnyRef
```

But why is such the variance of these classes? The reason is explained by the following two short arguments.

# **Covariance of pairs**

Assume that there is a pair `(a, b)` whose type is `Tuple2[A, B]`. Obviously, the type of its first component is `A` and the type of its second component is `B`. Also, suppose that `A <: C` and `B <: D`. Then, by subsumption, `a` is also of type `C` and `b` is also of type `D`. This implies that `(a, b)` is also of type `Tuple2[C, D]`. In other words,

```
Tuple2[A, B] <: Tuple2[C, D]
```

when `A <: C` and `B <: D`.

# **Contravariance of functions**

Assume we have an object `f` of type `Function1[A, B]`. If `B <: D`, then, by subsumption, `f` produces also results of type `D`. Assume that `C <: A`. By subsumption, `f` accepts also arguments of type `C`. This means that

```
Function1[A, B] <: Function1[C, D]
```

if `C <: A` and `B <: D`.

# **Exercise 3.15**

How do you think the types vary of a function with two arguments, that is, of type `Function2[T1, T2, R]`?

# **Invariance of mutable pairs**

A mutable pair is one whose components can be updated. A simple definition of such a mutable pair follows:

```
class mTuple2[T1,T2] (private var x: T1, private var y: T2){
def _1: T1 = x
def _2: T2 = y
def s_1(x : T1) = this.x = x
```