![](bbox=[0.21, 0.06, 0.78, 0.36])

FIGURE 35.1: This figure shows single rotations to the left and the right. These rotations can be used when a node becomes unbalanced because the outer grandchild on the left or the right grows too tall.

In the situation where an internal grandchild, that is to say the right child of the left child or the left child of the right child, has grown to make the tree unbalanced two rotations are required. The first rotation is applied to the child that has the greater height, moving it outward. The second rotation then moves the parent to the opposite side. Figure 35.2 shows how this works. Note that each step in these double rotations is one of the single rotations shown in figure 35.1. This is significant in code as well because after the single rotations have been implemented, it is a simple task to use them to build a double rotation.

# 35.2.2 Implementation

To implement an AVL tree, we will use the immutable BST written in chapter 29 as a base and edit it appropriately. Making a mutable AVL tree is left as an exercise for the reader. Like that tree, we have a public type that represents a tree with no functionality. We also have two private classes that implement the public type. The top level type has two additions for functionality, rotate and height, as well as one for debugging purposes, verifyBalance. The rotate method is supposed to check the balance and perform appropriate rotations if needed. The height member stores the height of the node. It is an abstract val so the subtypes have to provide a value. Code for this is shown here.

```
package scalabook.adt

abstract sealed class ImmutableAVLTreeMap[K <% Ordered[K],+V] extends Map[K,V] {
  def +[B >: V] (kv: (K,B)) : ImmutableAVLTreeMap[K,B]
  def -(K): ImmutableAVLTreeMap[K,V]
  def rotate:ImmutableAVLTreeMap[K,V]
  val height:Int
  def verifyBalance:Boolean
}
```