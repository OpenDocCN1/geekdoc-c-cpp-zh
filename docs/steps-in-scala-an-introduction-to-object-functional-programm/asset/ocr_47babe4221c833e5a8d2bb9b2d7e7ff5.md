```
```
if (aPrec < opPrec)
  aStr = "(" + aStr + ")"
if (bPrec < opPrec)
  bStr = "(" + bStr + ")"
aStr + " " + op + " " + bStr
}
```
```

And the following functions implement the same idea for unary operators:

```
```
def combineUnary(op: String, e: Expr) = {
  val eStr = pretty(e)
  op +
  if (precedence(e) < unPrec)
    "(" + eStr + ")"
  else
    eStr
}
```
```

Now, it is straightforward to define function pretty_printer:

```
```
def pretty_printer(e: Expr) =
  e match {
    case Num(x) => x.toString
    case Chi => "x"
    case BinOp(o,l,r) => combineBinary(o,l,r)
    case UnOp(o,u) => combineUnary(o,u)
    case Fun(n,e) => n + "(" + pretty_printer(e) + ")"
  }
```
```

The reader may have noticed that we have tackled the pretty-printing problem by dividing the task into smaller subtasks and solving the subtasks first. The complete solution is then a synthesis of the smaller solutions. One can say that this is a typical example of the divide-and-conquer programming methodology.

Exercise 13.6 Change the definition of expressions, so that each expression type defines its precedence. For example, one could redefine Expr as follows:

```
```
sealed abstract class Expr {
  def precedence: int
}
```
```