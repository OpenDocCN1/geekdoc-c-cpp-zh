This happens because the default behavior is for type parameters to be invariant. That means that types with different type parameters are always unrelated, regardless of the inheritance relationships between the main types or the type parameters.

The type MoreStuff does not even have to be involved. You might expect that Stuff[String] should be a subtype of Stuff[AnyRef]. However, if A is invariant that is not the case either, as shown here.

```
```scala
scala> val s = new Stuff("Hi")
s: Stuff(String) = Stuff@c8d310f
```
```

```
```scala
scala> hasNull(s)
<console>:11: error: type mismatch;
 found   : Stuff[String]
 required: Stuff[AnyRef]
Note: String <: AnyRef, but class Stuff is invariant in type A.
You may wish to define A as +A instead. (SLS 4.5)
  hasNull(s)
```
```

As the error message above indicates, this could be fixed by using the type parameter +A instead of just A. That makes the type parameter covariant. When the type parameter is covariant, the full types will be subtypes if the parameters are subtypes and the main types are the same or subtypes. In this particular example just adding a + will make this work.

```
```scala
class Stuff[+A](val a:A)
```
```

With this one character, everything else from above will work.

So you might wonder why invariance is the default instead of covariance. To make that clear, consider the following change to Stuff and a function that works on it.

```
```scala
class Stuff[A](var a:A)
def changeStuff(s:Stuff[AnyRef]) = s.a = List(1,2,3)
```
```

Now that the a member is a var, things are a bit different. Consider what happens if Scala let you pass in an instance of Stuff[String]. In that object, a has to be a String. This function would try to assign to it a List[Int], an operation that should clearly fail. The switch to a var makes covariance for this class unsafe. Scala can even tell you that.

```
```scala
class Stuff[+A](var a:A)
<console>:7: error: covariant type A occurs in contravariant position in type A of
value a
class Stuff[+A](var a:A)
          ^
```
```

As the error message indicates, it is the assignment method into the var that is really causing the problem. This also shows that Scala can tell it if is safe for a type to be covariant or contravariant. It is always safe to invariant. That why invariant is the default. The algorithm that Scala uses to determine what is safe is beyond the scope of this appendix, but a good rule of thumb is that when the type is passed into a method that is a contravariant position. When they are returned from methods that is a covariant position. For a type parameter to be either covariant or contravariant, it can not occur in a position of the other end. Since a public var implicitly makes one of each, any type of a public var has to be invariant.