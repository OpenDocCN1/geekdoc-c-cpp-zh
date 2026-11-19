
at the top of the GUI and have it update a value in the vars map that is associated with the name "t" for use in formulas.

```
// Add this.
@Transient private var lTimeSlider: Slider = null
```

...

```
// Add this.
private def timeSlider = {
if(lTimeSlider==null) {
min = 0
max = 800
listenTo(this)
reactions += {
case vc:ValueChanged =>
vars("t") = value
drawPanel.repaint()
}
}
if(vars.contains("t")) vars("t") = 0
lTimeSlider.value = vars("t").toInt
}
lTimeSlider
}
```

...

```
// Change this.
}, new SplitPane(Orientation.Horizontal,
new BorderPanel {
layout ++ new ScrollPane(drawPanel) -> Center
layout ++ timeSlider -> North
},
commandPanel))
```

The vars map was put in place when we added the Reverse Polish Notation (RPN) calculator to the commands. It can be used again here in connection with the Formula type. This is not just reuse, it adds power. Now the commands can be used to set variables that are referenced in formulas. All we need now is to make something that we draw utilize the formulas as well.

This is not hard to do either. For example, the width and height of the DrawRectangle type can be changed to use formulas with the following alterations.

```
class DrawRectangle(p:DrawTransform,
private var width:Formula = new Formula("100.00"),
private var height:Formula = new Formula("100.00"),
private var color:Color = Color.black) extends DrawLeaf {
```

...

```
def draw(g:Graphics2D) {
g.setPaint(color)
g.fill(new Rectangle2D.Double(0,0,width.eval(drawing.vars),height.eval(drawing.vars)))
}
...
```

```
contents += new TextField(width.toString) {
  listenTo(this)
  reactions += { case e:EditDone => width = new Formula(text) }
}
contents += new TextField(height.toString) {
  listenTo(this)
  reactions += { case e:EditDone => height = new Formula(text) }
}
...
```

```
object DrawRectangle {
  def apply(p:DrawTransform,data:xml.Node) = {
    new DrawRectangle(p,new Formula(data "@width".text),new
    Formula(data "@height".text),
    new Color(java.lang.Long.parseLong(data "@color").text, 16).toInt))
  }
}
```

The changes can be summarized as making width and height be of type Formula instead of Double, then altering the few other parts of the code that are required to make those changes compile. You can make similar changes to DrawTransform by changing the transformValue from an Array[Double] to an Array[Formula] and then making minor alterations to fix the syntax errors that creates. This same procedure of changing Double to Formula and fixing syntax errors can be applied to any other drawables that you want. The benefit of doing this is that you can then make it so that your drawing changes as you move the slider. This allows simple animation or other effects to be produced.

## 29.2.1 Formula Tree Traversals and In-order Traversal

For the formula tree, the in-order traversal is well defined if we make the rule that for binary operator nodes, the left child is handled first, followed by the current node, and then the right child. It is interesting to consider the three different traversals, pre-order, post-order, and in-order, on the tree shown in figure 29.4.

- Pre-order: + * 3 - 5 * x x
- Post-order: 3 x 5 - * x x * +
- In-order: 3 * x - 5 + x * x

The in-order traversal is the original formula as we are used to seeing it, but without the parentheses. The parentheses are required for in-order expressions to get the proper order of operations. The pre-order version is similar to the syntax of languages like LISP and Scheme. In Scheme, this expression would be written as (+ (* 3 (- x 5)) (* x x)). Parentheses are again needed to specify order of operation, but it is easy to extend the syntax so that more than two operands can be specified for any operator. The post-order traversal is exactly what you would enter into a RPN calculator and needs no parentheses to specify order of operation. While you might not normally think of equations as trees, it turns out that form contains their meaning very nicely and translates easily into different useful versions of the expression.

## 29.3 Binary Search Trees: Binary Trees as Maps

The example above is a fun use of a tree and an interesting illustration of the power of trees. However, the most use of these structures is for storing data. In this section we will explore the details of the binary search tree, BST, as a means of implementing the Map ADT.

The nature of the map ADT was described in chapter 20 when we looked at the ones that are built into the Scala collections libraries. A binary search tree is first a binary tree. This is a tree that allows 0, 1, or 2 children per node. In the case of the BST, the children are typically called left and right, and it is possible to have a right child without having a left. At least part of the data stored in nodes includes a key that has a complete ordering. That means that for any two key values you can ask whether one is less than, equal to, or greater than the other. The primary criteria for a BST is that descendants to the left have lesser key values while descendants to the right have greater key values.

The name binary search tree should bring to mind the binary search that was discussed in chapter 13. This is not by accident. A well-balanced BST will behave much like a binary search when the user looks for elements. To understand this, we will consider an example. Figure 29.5 shows an example BST that uses basic integers for keys to keep things simple. This tree contains the values 0 - 9 in a proper BST organization.1 The bold arrows indicate the path taken by a search for the value 2.

Adding new elements to a basic BST is fairly straightforward. If the tree is empty, there is no root, then we make a node with the current element and make the root. For any other situation, we start at the root and walk down in the same way we would for a search, going to the left when the new value is less than what is stored in the node and to the right when it is greater. Eventually this process reaches a point where there is no child in the indicated direction. A new node is created to store the new value and it is placed at that location in the tree. Figure 29.6 goes through this process adding the values 5, 3, 1, 8, 7, 4, 2, 9, 0, 6 in that order. The result is the tree shown in figure 29.5. Note that the order of adding the numbers is significant. While some other orderings would produce the same tree, most will not.

The process of removing from a BST is a bit more complex than adding. Consider the situation where we want to remove the node with the value 5 from our sample tree. This happens to be the root node. We can not simply take it away as that would leave us with two separate trees. We have to do something that modifies the tree in a way so that the result is still valid BST. One approach to this would be to put the right subtree at the bottom right of the left subtree or vice versa. In this case that would put either the 8 right of 4 or the 3 left of 7. While these technically work, they are far from ideal because they have a tendency to unbalance the tree. We will see shortly how that can make a big difference.

The other approach is to move the data from a lower node, which is easier to remove, up to replace the 5 and then remove that lower node. Nodes are easy to remove if they

![](img/ac77fa5629f6b6775571d77945ea990e_780_0.png)

FIGURE 29.5: This is an example of a binary search tree using integer value keys. Searching for an element in the tree follows steps very much like those a binary search would perform. The bold arrows show the path that would be taken in a search for the value 2.

have zero or one child. Of course, the data that is moved has to be able to take the place of the node being removed without breaking the proper ordering of the tree. There are only two nodes that can do that, the greatest element on the left or the smallest element on the right. In this case, those are the values 4 and 6. If 5 were replaced by either of those, the rest of the tree structure remains perfectly intact and retains proper ordering. While this procedure is fairly easy to describe, unfortunately it has many special cases that have to be dealt with.

The following is code that uses a BST to implement a mutable map from the Scala libraries. This has type parameters for both a key and value type, called K and V in this code. The TreeMap must be passed a comparison function at construction. This provides the complete ordering that is needed for the keys. The mutable.Map type has four abstract methods that must be implemented, +=, -=, get, and iterator. A complete implementation is shown here.

```
package scalabook.adt

import collection.mutable
import annotation._

class TreeMap[K,V](comp: (K,K)=>Int) extends mutable.Map[K,V] {
  private class Node(var key:K, var data:V) {
    var left:Node = null
    var right:Node = null
  }

  private var root:Node = null

def +=(kv:(K,V)) = {
```
