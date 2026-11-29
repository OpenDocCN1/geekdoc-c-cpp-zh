IComparable, could be replaced at compile time by any other type that implements the necessary operators and methods.]

```
1 // Fig. 19.23: BinaryTreeLibrary2.cs
2 // Declaration of class TreeNode and class Tree.
3 using System;
4
5 namespace BinaryTreeLibrary2
6 {
7 // class TreeNode declaration
8 class TreeNode
9 {
10 // automatic property LeftNode
11 public TreeNode LeftNode { get; set; }
12
13 // automatic property Data
14 public IComparable Data { get; private set; }
15
16 // automatic property RightNode
17 public TreeNode RightNode { get; set; }
18
19 // initialize Data and make this a leaf node
20 public TreeNode(IComparable nodeData)
21 {
22 Data = nodeData;
23 }
24
25 // insert TreeNode into Tree that contains nodes;
26 // ignore duplicate values
27 public void Insert(IComparable insertValue)
28 {
29 if (insertValue.CompareTo(Data) < 0) // insert in left subtree
30 {
31 // insert new TreeNode
32 if (LeftNode == null)
33 {
34 LeftNode = new TreeNode(insertValue);
35 }
36 else // continue traversing left subtree
37 {
38 LeftNode.Insert(insertValue);
39 }
40 }
41 else if (insertValue.CompareTo(Data) > 0) // insert in right
42 {
43 // insert new TreeNode
44 if (RightNode == null)
45 {
46 RightNode = new TreeNode(insertValue);
47 }
48 else // continue traversing right subtree
49 {
```

Fig. 19.23 Declaration of class TreeNode and class Tree. (Part 1 of 3.)