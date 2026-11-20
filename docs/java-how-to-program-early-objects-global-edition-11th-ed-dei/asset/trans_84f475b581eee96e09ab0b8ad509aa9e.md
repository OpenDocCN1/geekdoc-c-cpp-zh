

![](img/4280821619cd5e3c795c4b5e26f298e0_921_0.png)

**Fig. 21.13** | 二叉树图形表示。

大于该子树父节点中的值。图 21.14 展示了包含 12 个整数值的二叉搜索树。与一组数据对应的二叉搜索树的形状可能会有所不同，具体取决于将值插入树中的顺序。

![](img/4280821619cd5e3c795c4b5e26f298e0_921_1.png)

**Fig. 21.14** | 包含 12 个值的二叉搜索树。

图 21.15–21.16 创建一个泛型二叉搜索树类，并使用它来操作整数树。图 21.16 中的应用程序使用递归中序、先序和后序遍历遍历树（即，遍历其节点）（树几乎总是以递归方式处理）。程序生成 10 个随机数，并将每个数插入树中。类 Tree<E> 在包 com.deitel.datastructures 中声明，以便重用。

```java
// Fig. 21.15: Tree.java
// TreeNode and Tree class declarations for a binary search tree.
package com.deitel.datastructures;

// TreeNode definition
class TreeNode<E extends Comparable<E>> {
   // package access members
   TreeNode<E> leftNode;
   E data; // node value
   TreeNode<E> rightNode;
}
```

**Fig. 21.15** | 二叉搜索树的 TreeNode 和 Tree 类声明。（第 1 部分，共 3 部分。）

```java
// constructor initializes data and makes this a leaf node
public TreeNode(E nodeData) {
data = nodeData;
leftNode = rightNode = null; // node has no children
}

// locate insertion point and insert new node; ignore duplicate values
public void insert(E insertValue) {
// insert in left subtree
if (insertValue.compareTo(data) < 0) {
// insert new TreeNode
if (leftNode == null) {
leftNode = new TreeNode<E>(insertValue);
}
else // continue traversing left subtree recursively
leftNode.insert(insertValue);
}
// insert in right subtree
else if (insertValue.compareTo(data) > 0) {
// insert new TreeNode
if (rightNode == null) {
rightNode = new TreeNode<E>(insertValue);
}
else { // continue traversing right subtree recursively
rightNode.insert(insertValue);
}
}
}
}

// class Tree definition
public class Tree<E extends Comparable<E>> {
private TreeNode<E> root;

// constructor initializes an empty Tree of integers
public Tree() {
root = null;
}

// insert a new node in the binary search tree
public void insert(E insertValue) {
if (root == null) {
root = new TreeNode<E>(insertValue); // create root node
}
else {
root.insert(insertValue); // call the insert method
}
}

// begin preorder traversal
public void preorderTraversal() {
preorderHelper(root);
}
```

**Fig. 21.15** | 二叉搜索树的 TreeNode 和 Tree 类声明。（第 2 部分，共 3 部分。）

```java
// recursive method to perform preorder traversal
private void preorderHelper(TreeNode<E> node) {
   if (node == null) {
      return;
   }

   System.out.printf("%s ", node.data); // output node data
   preorderHelper(node.leftNode); // traverse left subtree
   preorderHelper(node.rightNode); // traverse right subtree
}

// begin inorder traversal
public void inorderTraversal() {
   inorderHelper(root);
}

// recursive method to perform inorder traversal
private void inorderHelper(TreeNode<E> node) {
   if (node == null) {
      return;
   }

   inorderHelper(node.leftNode); // traverse left subtree
   System.out.printf("%s ", node.data); // output node data
   inorderHelper(node.rightNode); // traverse right subtree
}

// begin postorder traversal
public void postorderTraversal() {
   postorderHelper(root);
}

// recursive method to perform postorder traversal
private void postorderHelper(TreeNode<E> node) {
   if (node == null) {
      return;
   }

   postorderHelper(node.leftNode); // traverse left subtree
   postorderHelper(node.rightNode); // traverse right subtree
   System.out.printf("%s ", node.data); // output node data
}
```

**Fig. 21.15** | 二叉搜索树的 TreeNode 和 Tree 类声明。（第 3 部分，共 3 部分。）

```java
// Binary tree test program.

import java.security.SecureRandom;
import com.deitel.datastructures.Tree;

public class TreeTest {
   public static void main(String[] args) {
      Tree<Integer> tree = new Tree<Integer>();
      SecureRandom randomNumber = new SecureRandom();
```

**Fig. 21.16** | 二叉树测试程序。（第 1 部分，共 2 部分。）

```java
System.out.println("Inserting the following values: ");
// insert 10 random integers from 0-99 in tree
for (int i = 1; i <= 10; i++) {
   int value = randomNumber.nextInt(100);
   System.out.printf("%d ", value);
   tree.insertNode(value);
}
System.out.printf("%n%n%sPreorder traversal%n");
tree.preorderTraversal();
System.out.printf("%n%n%sInorder traversal%n");
tree.inorderTraversal();
System.out.printf("%n%n%sPostorder traversal%n");
tree.postorderTraversal();
System.out.println();
}
}
```

正在插入以下值：
49 64 14 34 85 64 46 14 37 55
先序遍历
49 14 34 46 37 64 55 85
中序遍历
14 34 37 46 49 55 64 85
后序遍历
37 46 34 14 55 85 64 49

**Fig. 21.16** | 二叉树测试程序。（第 2 部分，共 2 部分。）

让我们来逐步了解二叉树程序。类 TreeTest 的 main 方法（图 21.16）首先实例化一个空的 Tree<E> 对象，并将其引用赋给变量 tree（第 8 行）。第 14–18 行随机生成 10 个整数，每个整数都通过调用方法 insertNode（第 17 行）插入二叉树中。然后，程序对树执行先序、中序和后序遍历（这些内容将在稍后解释）（分别在第 21、24 和 27 行）。

## 类 Tree<E> 概述

类 Tree<E>（图 21.15，第 44–101 行）要求其类型参数实现 Comparable 接口，以便树中插入的每个值都可以与现有值进行比较，从而找到插入点。该类的私有 root（第 45 行）实例变量是指向树根节点的 TreeNode<E> 引用。Tree<E> 的构造函数（第 48 行）将 root 初始化为 null，以指示树为空。该类包含方法 insertNode（第 51–58 行）用于在树中插入新节点，以及方法 preorderTraversal（第 61 行）、inorderTraversal（第 75 行）和 postorderTraversal（第 89 行）用于启动树遍历。这些方法中的每一个都会调用一个递归的私有实用方法，以对树的内部表示执行遍历操作。

## 树方法 insertNode

类 Tree<E> 的方法 insertNode（第 51–58 行）首先确定树是否为空。如果是，第 53 行创建一个新的 TreeNode，用树中正在插入的值对其进行初始化，并将新节点分配给引用 root。如果树不为空，第 61 行调用 TreeNode 方法 insert（第 19–40 行），该方法递归确定新节点在树中的位置，然后在该位置插入节点。在二叉搜索树中，节点只能作为叶节点插入。

## TreeNode 方法 insert

TreeNode<E> 方法 insert 将要插入的值与当前节点中的数据值进行比较。如果插入值小于当前节点的数据（第 21 行），程序将确定左子树是否为空（第 23 行）。如果是，第 24 行分配一个新的 TreeNode，用正在插入的值对其进行初始化，并将新节点分配给引用 leftNode。否则，第 27 行递归地为左子树调用 insert，以将值插入左子树。如果插入值大于当前节点的数据（第 31 行），程序将确定右子树是否为空（第 33 行）。如果是，第 34 行分配一个新的 TreeNode，用正在插入的值对其进行初始化，并将新节点分配给引用 rightNode。否则，第 37 行递归地为右子树调用 insert，以将值插入右子树。

二叉搜索树有助于重复值消除。在构建树时，插入操作会识别出插入重复值的尝试，因为重复值在每次比较中都遵循与原始值相同的“向左”或“向右”决策。因此，插入操作最终会将重复值与包含相同值的节点进行比较。此时，插入操作可以决定丢弃重复值（如本示例中所做）。在我们的 Tree<E> 实现中，如果 insertValue 已经在树中，则会被简单地忽略。请注意，10 个随机生成的值中的两个重复值被忽略了。

## Tree<E> 方法 preorderTraversal、inorderTraversal 和 postorderTraversal

方法 preorderTraversal、inorderTraversal 和 postorderTraversal 分别调用 Tree 辅助方法 preorderHelper（第 64–72 行）、inorderHelper（第 78–86 行）和 postorderHelper（第 92–100 行），以遍历树并打印节点值。

引用 root 是程序员不应能访问的实现细节。通过提供这些辅助方法，类 Tree<E> 使客户端代码能够启动遍历，而无需将根节点传递给方法。方法 preorderTraversal、inorderTraversal 和 postorderTraversal 将私有 root 引用传递给相应的辅助方法以启动遍历。每个辅助方法的基本情况确定其接收到的引用是否为 null，如果是，则立即返回。

让我们从二叉搜索树的中序遍历开始，该遍历按升序打印节点值。创建二叉搜索树的过程实际上对数据进行了排序；因此，它被称为二叉树排序。方法 inorderHelper（第 78–86 行）定义了中序遍历的步骤：

- 通过调用 inorderHelper 遍历左子树（第 83 行）。
- 处理节点中的值（第 84 行）。
- 通过调用 inorderHelper 遍历右子树（第 85 行）。

