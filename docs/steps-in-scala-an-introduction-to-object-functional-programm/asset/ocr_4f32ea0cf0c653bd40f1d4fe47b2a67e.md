# 3.2 More about pattern matching

certain cases this fails. Thus, the language designer suggests enclosing the identifier in backticks (the patterns are called stable identifier patterns, see Section 6.7.1 for an explanation and a real usage example). Unfortunately, even this fails in certain cases. Thus, it is wise to plan ahead before attempting to use bare identifiers in pattern matching. Fortunately, things are clearer when one uses identifiers in constructors of case classes. We have presented many usage examples of this kind in the previous section, so there is no reason to present more examples.

Patterns can also be used to process lists as was explained in Section 2.13. However, what we did not mention is how to specify patterns that, for example, match a list whose second element is the number two while we do not care whether it is followed by zero, one or more elements. Cases like this can be specified with the pattern `*`, which is like `_` except that it may match any number of elements within a list. However, note that this pattern must be used only in cases like the one demonstrated in the code snippet that follows:

```
var A = List(1,2,3)
A match {
  case List(_,2,*) => println("matches")
  case _ => println("failure")
}
```

The code will print “matches” since A is a list whose second element is the number two. In conclusion, the pattern `*` cannot be used with general patterns that involve the `::` operator.

We can even use tuples as expressions to be matched by and tuples patterns to match expressions. The following function shows how this works:

```
def isTall(x:Tuple3[String,Int,Double]) : String =
  x match {
    case (x,_,z) if z >= 1.65 => x + " is tall"
    case (x,_,_) => x + " is not tall"
  }
```

This function takes as argument a triple, that is, a tuple that consists of three elements. In general, the type of tuple is specified as follows,

Tuple_n[T_1, T_2, ..., T_n],

where T_i is the type of the ith element of the tuple. Another interesting thing about this function is the use of pattern guards. This is a feature of Scala that is activated if a pattern is matched. In this case, some additional tests are performed and depending on the outcome of the test, the pattern matches or fails. Thus, only if the value of the third element of the triple is greater than or equal to 1.65, does the pattern