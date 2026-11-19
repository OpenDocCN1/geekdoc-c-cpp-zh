```
} catch {
    case ex:NumberFormatException => new VariableNode(f)
    } else {
    f(opLoc) match {
    case '+' => new BinaryOpNode(parse(f.take(opLoc)), parse(f.drop(opLoc+1))),
    case '-') => new BinaryOpNode(parse(f.take(opLoc)), parse(f.drop(opLoc+1))),
    case '_') => new BinaryOpNode(parse(f.take(opLoc)), parse(f.drop(opLoc+1))),
    case '*') => new BinaryOpNode(parse(f.take(opLoc)), parse(f.drop(opLoc+1))),
    case '/') => new BinaryOpNode(parse(f.take(opLoc)), parse(f.drop(opLoc+1))),
    }
    }
}
```

```
private trait Node extends Serializable {
    def eval(vars:Map[String,Double]):Double
}
```

```
private case class NumberNode(num:Double) extends Node {
    def eval(vars:Map[String,Double]):Double = num
}
```

```
private case class VariableNode(name:String) extends Node {
    def eval(vars:Map[String,Double]):Double = vars get name getOrElse 0.0
}
```

```
private case class BinaryOpNode(left:Node, right:Node, op:(Double,Double) => Double) extends Node {
    def eval(vars:Map[String,Double]):Double = op(left eval vars,right eval vars)
}
```

```
private case class SingleOpNode(arg:Node, op:Double => Double) extends Node {
    def eval(vars:Map[String,Double]):Double = op(arg eval vars)
}
```

This code includes a class called Formula, in addition to the object, so that you can instantiate an object of the Formula type and that will parse the string once, then remember the tree for later evaluations. Calling Formula.eval on the companion object will be even slower than what was done before, but it has been left in for simple "one-off" calls. The import at the top makes it so that the Map type we are using is general and can be mutable or immutable.

Going through this code closely, you will see that there are a few places where we use a fundamentally different style for our Scala code. There are a number of places where methods are used with operator notation, even when they have normal names. For example, root eval vars near the top. This is the same as root.eval(vars). The eval method is just used with an operator syntax so there is no dot and no parentheses are required. This style is quite common among professional Scala developers and it will appear more as we go through the book.

With this code written, we can add significant functionality to our drawing. First, we need to make a few additions and minor alterations to the Drawing type to put a Slider