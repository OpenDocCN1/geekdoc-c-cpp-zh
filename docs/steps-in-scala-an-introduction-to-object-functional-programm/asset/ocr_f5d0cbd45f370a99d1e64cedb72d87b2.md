```
scala> usrbin / EmptyPath == usrbin
res2: Boolean = true
```

Regarding a path combination, EmptyPath leaves the other operand unchanged. Using a near-mathematical notation, the property p / EmptyPath = EmptyPath / p = p holds. Generally speaking, for a binary operation · and an object a, another element id such that

```
a · id = id · a = a
```

is called the identity object. We say the identity and not just an identity, because it can be proved that there is only one object with this particular property.

Now we are ready for the introduction of another algebraic structure. A monoid is a semigroup equipped with an identity. For example, the integers with addition as the binary operation form a monoid and the identity is the number zero. For integers with multiplication, the identity is the number one. Paths form a monoid with EmptyPath as the identity path.

We can code the relevant Scala abstraction as:

```
trait Monoid[A] extends Semigroup[A] {
 def ident: A
}
```

Alternatively, we can make a standalone definition for an identity abstraction

```
trait Identity[+A] {
 def ident: A
}
```

and then mix in the appropriate ingredients

```
trait Monoid[A] extends Semigroup[A] with Identity[A]
```

Returning to our paths problem domain, we need

```
object PathIdentity extends Identity[Path] {
 def ident = EmptyPath
}
```