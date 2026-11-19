
It is also possible to handle the parent after the children. This gives a post-order traversal.

The post-order traversal for our sample tree has the following order for handling nodes: I, D, J, E, F, B, K, L, M, G, H, C, A. In this ordering, each node comes after all of its descendants. As a result, the root has to come last. The lowest element on the left side comes first. Using the Node class defined above, a post-order traversal could be written this way.

```scala
def postorder(n: Node, handler: A => Unit) {
  n.children.foreach(n2 => postorder(n2,handler))
  handler(n.data)
}
```

Note that the only change is that the call to handler has moved below the processing of the children.

It is also possible to put the handling of the current node between some of the children. This produces an in-order traversal. For a general tree where each node can have an arbitrary number of children, this traversal is not particularly well defined. We will revisit this traversal later on when we have trees with somewhat more limited structures.

The depth-first traversals, where children are handled before following siblings, works well with recursion because the memory of the stack keeps track of what is happening for nodes where only some of the children have been processed. It turns out we could write a depth-first traversal without recursion using the Stack types we wrote back in chapters 24 and 25. This code would push the root node, then loop while the stack is not empty, popping elements off, handling them, and pushing the children. The code for this looks like the following.

```scala
def loopPreorder(r: Node, handler: A => Unit) {
  val stack = new ListStack[Node]
  stack.push(r)
  while(!stack.isEmpty) {
    val n = stack.pop
    handler(n.data)
    n.children.reverse.foreach(stack.push)
  }
}
```

The call to reverse on the children ensures that children are handled from left to right as the last one pushed to the stack will be the first one processed.

Handling the siblings and cousins, before the children produces a fundamentally different type of traversal called a breadth-first traversal. This runs across each level, or generation, of the tree from left to right before going to the next level down. This type of traversal does not work with recursion. Instead of repeatedly trying different paths down from a node, which recursion does well, this simply runs across nodes of the same depth. This approach does not have the same branching type of behavior that characterizes recursion. Indeed, to implement this type of traversal, one uses a queue instead of a stack. Here is an example implementation.

```scala
def breadthFirst(r: Node, handler: A => Unit) {
  val queue = new ListQueue[Node]
  queue.enqueue(r)
  while(!queue.isEmpty) {
    val n = queue.dequeue()
    handler(n.data)
    n.children.foreach(queue.enqueue)
  }
}
```

![](img/ac77fa5629f6b6775571d77945ea990e_774_0.png)

FIGURE 29.4: This figure shows the recursion that happens when we parse the formula 3*(x-5)+x*x on the left side. On the right is the tree that we would want to build from this formula.

Note how this looks nearly the same as the loop based pre-order traversal except with a queue instead of a stack. If you run this on our sample tree the order of handling is A, B, C, D, E, F, G, H, I, J, K, L, M.

## 29.2 Project Integration: Formula Parsing

As already noted, there is a tree in the current project code that keeps track of, and gives order to, the drawables. In this section we will add a somewhat different type of tree to our formula parsing code that will make formula evaluation faster so that we can introduce variables and evaluate the same variable many times using different values for the variables. We can then add an extra element to the GUI that adjusts a time variable so that our drawings can have animation.

Recall that the formula parser found the lowest priority operator, and split on that. It recursively evaluated the two sides and combined their answers using the operator that was found. This involves a lot of string manipulation and running through the string to find things. However, this same process can generate a nice tree structure that is fast to evaluate.

Figure 29.4 shows two different trees. On the left is a tree showing the recursion, assuming the function were augmented to handle variables. Each node is a function call with the string that would be passed into that call. On the right is a tree with the significant operator, number, or variable from each call. This tree effectively represents the original formula and can be used for fast evaluation.

To do this, we make a trait that represents a node in the tree, and give it a method so that it can be evaluated. We then make classes that inherit from that trait, which define all the different types of nodes that we want to have. The evalParse function that we wrote previously can be changed to just do a parse and return a Node instead of a Double. The following code shows an implementation of that. In addition to parsing to a tree, this code adds support for some trigonometric functions and a square root function.

```scala
package scalabook.util

import scala.collection.Map

class Formula(val formula:String) extends Serializable {
  private val root = Formula.parse(formula)

  def eval(vars:Map[String,Double]):Double = root.eval vars

  override def toString = formula
}

object Formula {
  val ops = "*+/- ".toSet

  def eval(form:String, vars:Map[String,Double] = null):Double = {
    val root = parse(form.filter(_ != ' '))
    root.eval(vars)
  }

  private def parse(f:String):Node = {
    var opLoc = -1
    var parensCount = 0
    var i = f.length-1
    while(i>=0) {
      if(f(i)=='(') parensCount += 1
      else if(f(i)==')') parensCount -= 1
      else if(parensCount==0 && (f(i)=='+' || f(i)=='-' && !ops.contains(f(i-1)))) {
        opLoc = i
        i = -1
      } else if(parensCount==0 && opLoc == -1 && (f(i)=='*' || f(i)=='/')) {
        opLoc = i
      }
      i -= 1
    }

    if(opLoc<0) {
      if(f(0)=='"') {
        parse(f.substring(1,f.length-1))
      } else if(f.startsWith("sin")) {
        new SingleOpNode(parse(f.substring(4,f.length-1)),math.sin)
      } else if(f.startsWith("cos")) {
        new SingleOpNode(parse(f.substring(4,f.length-1)),math.cos)
      } else if(f.startsWith("tan")) {
        new SingleOpNode(parse(f.substring(4,f.length-1)),math.tan)
      } else if(f.startsWith("sqrt")) {
        new SingleOpNode(parse(f.substring(5,f.length-1)),math.sqrt)
      } else try {
        new NumberNode(f.toDouble)
      } catch {
        case ex:NumberFormatException => new VariableNode(f)
      }
    } else {
      f(opLoc) match {
        case '+' => new BinaryOpNode(parse(f.take(opLoc)), parse(f.drop(opLoc+1)), _ + _)
        case '-' => new BinaryOpNode(parse(f.take(opLoc)), parse(f.drop(opLoc+1)), _ - _)
        case '*' => new BinaryOpNode(parse(f.take(opLoc)), parse(f.drop(opLoc+1)), _ * _)
        case '/' => new BinaryOpNode(parse(f.take(opLoc)), parse(f.drop(opLoc+1)), _ / _)
      }
    }
  }
}

private trait Node extends Serializable {
    def eval(vars:Map[String,Double]):Double
}

private case class NumberNode(num:Double) extends Node {
    def eval(vars:Map[String,Double]):Double = num
}

private case class VariableNode(name:String) extends Node {
    def eval(vars:Map[String,Double]):Double = vars get name getOrElse 0.0
}

private case class BinaryOpNode(left:Node, right:Node, op:(Double,Double) => Double) extends Node {
    def eval(vars:Map[String,Double]):Double = op(left eval vars, right eval vars)
}

private case class SingleOpNode(arg:Node, op:Double => Double) extends Node {
    def eval(vars:Map[String,Double]):Double = op(arg eval vars)
}
```

This code includes a class called Formula, in addition to the object, so that you can instantiate an object of the Formula type and that will parse the string once, then remember the tree for later evaluations. Calling Formula.eval on the companion object will be even slower than what was done before, but it has been left in for simple "one-off" calls. The import at the top makes it so that the Map type we are using is general and can be mutable or immutable.

Going through this code closely, you will see that there are a few places where we use a fundamentally different style for our Scala code. There are a number of places where methods are used with operator notation, even when they have normal names. For example, root eval vars near the top. This is the same as root.eval(vars). The eval method is just used with an operator syntax so there is no dot and no parentheses are required. This style is quite common among professional Scala developers and it will appear more as we go through the book.

With this code written, we can add significant functionality to our drawing. First, we need to make a few additions and minor alterations to the Drawing type to put a Slider
