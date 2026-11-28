evaluates to false since no element of A is greater than six. On the other hand, method forall examines all elements of a list and if all of them have a property, then it returns true. For example, the expression

```
A.forall(e => e < 10)
```

evaluates to true since all elements of A are less than 10. Method filter yields a list that includes all elements that have a particular property. For instance, the following code snippet

```
var B = A.filter(e => e % 2 == 0)
println(B)
```

will print the List(4, 2), that is, a list that contains all even elements of A. Method filter may have many applications. For example, the following function implements the quicksort sorting algorithm of Tony Hoare. The function that follows is not really quicksort, but in a way looks like quicksort. The reason is that quicksort relies on destructive assignments, while the style of this function is functional. At any rate, this function does what it claims to do – it returns a list that contains the elements of its argument sorted.

```
def qsort(A: List[Int]): List[Int] =
if (A.isEmpty)
Nil
else {
val m = A.head
(qsort(A.tail.filter(e => e >= m))): ::
(List(m)): ::
(qsort(A.tail.filter(e => e < m))))
}
```

Expressions like A :: B :: C must fit on one line. Since the corresponding expression of the function definition above would not fit on one line of this book, we had to transform it into an expression of the following form:

```
(C) ::: ((B) ::: (A))
```

This alternative form can span over several lines.

# Exercise 2.34 Rewrite function qsort using pattern matching.

Method foreach has the same functionality as the corresponding method used by arrays. However, method map, which functions as method foreach, takes as argument a function that returns a type other than Unit, which is the type of all arguments of foreach. Here is an example that shows exactly what we mean: