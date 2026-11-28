Observe that the unit element is the empty string and addition is string concatenation. Similarly, we can define the required behavior for integers as follows:

```
implicit object intMonoid extends Monoid[Int] {
  val unit = 0
  def add (x: Int, y: Int) = x+y
}
```

Exercise 3.14 Define a boolMonoid object for Booleans.

The next step is to define a function that can sum up the elements of a list.

```
def sum[α] (a:List[α]) (implicit m:Monoid[α]):α =
  A match {
    case Nil => m.unit
    case x::xs => m.add(x,sum(xs) (m))
  }
```

We can now use this function in the following way:

```
val res1 = sum(List(1,2,3,4,5))(intMonoid)
```

However, it is possible to omit the second argument of the function, since the language processor can automatically infer which object it has to use. Thus, the following command

```
var res2 = sum(List("a", "b", "c", "d", "e", "f", "g"))
```

will correctly sum up the list of strings. The reason is that the proper value is chosen from those available. We treat the concept of monoid again in Section 8.10.2 when dealing with the path abstraction.

# 3.6.6 Inclusion polymorphism

As was noted previously, subtyping is a form of inclusion polymorphism, though this is valid only if a class definition is actually a type definition. The essence of subtyping is that if C' is a subclass of C and O' is an instance of C', then O' is an instance of C. Assume that A and B are two types, then A <: B denotes that A is a subtype of B. Using this notation, we can express subtyping as if C' <: C and O'.isInstanceOf[C'], then O'.isInstanceOf[C], where isInstanceOf is a Scala method that returns true if an object is an instance of some class. For example, class recCell (see page 39) is a subclass of class cell (also see page 39),