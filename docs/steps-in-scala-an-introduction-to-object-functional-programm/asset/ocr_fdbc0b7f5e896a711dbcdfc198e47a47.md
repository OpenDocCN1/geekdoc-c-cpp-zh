```
scala> var A = new Array[Char](10)
A: Array[Char] = Array(, , , , , , , , , )
```

```
scala> B.copyToArray(A,0)
```

```
scala> A
res26: Array[Char] = Array(a, b, c, d, e, , , , , )
```

The functions foldl and foldr are used very frequently in functional programming to compute various things. Typically, these operators are defined as follows:

```
foldl f y [x1,x2,...,xn] = f(f(...f(f(x1,y),x2),...),xn)
foldr f y [x1,x2,...,xn] = f(x1,f(x2,f(...f(xn,y)...))).
```

Here f is a binary operator and y a sort of unit element of the operator (for example, if the operator is +, then y = 0). In Scala the foldl and foldr operators are “called” /: and :/, respectively. Let us see how we can use these operators. Suppose we want to define a function that computes the sum of any list of integers. Then we can define this function using foldl as follows:

```
def sum(A: List[Int]): Int = (0 /: A)(_ + _)
```

Exercise 2.36 Assume that prod is a function that computes the product of all elements of a list of integers. Define function prod using foldl.

Let us now define function reverse as it is actually defined in Scala:

```
def rev(A: List[Int]) = (List[Int]() /: A) { (A,a) => a::A}
```

Note that List[Int]() is an annotated version of Nil, the empty list.

Exercise 2.37 Explain why function rev computes the reverse of a list.

As a final example, let us present a function that can compute the first n prime numbers using the sieve of Eratosthenes:

```
var A : List[Int] = List()
for (i<-2 to 100) A = A ++ List(i)
def sieve(B:List[Int]) : List[Int] =
B match {
case Nil => Nil
case x::xs => x::sieve(xs.filter(e => e % x > 0))
}
```