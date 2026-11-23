

```cpp
struct FamilyTreeNode {
    string name;
    Vector<FamilyTreeNode *> children;
};
```

A family tree is simply a pointer to one of these nodes.

A diagram showing the internal representation of the royal family tree appears in Figure 16-2. To keep the figure neat and orderly, Figure 16-2 represents the children as if they were stored in a five-element array; in fact, the children field is a vector that grows to accommodate any number of children. You will have a chance to explore other strategies for storing the children, such as keeping them in a linked list rather than a vector, in the exercises at the end of this chapter.

## 16.2 Binary search trees

Although it is possible to illustrate tree algorithms using family trees, it is more effective to do so in a simpler environment that has more direct application to programming. The family-tree example provides a useful framework for introducing the terminology used to describe trees, but suffers in practice from the complication that each node can have an arbitrary number of children. In many programming contexts, it is reasonable to restrict the number of children to make the resulting trees easier to implement.

One of the most important subclasses of trees—which has many practical applications—is a binary tree, which is defined to be a tree in which the following additional properties hold:

- Each node in the tree has at most two children.
- Every node except the root is designated as either a left child or a right child of its parent.

The second condition emphasizes the fact that child nodes in a binary tree are ordered with respect to their parents. For example, the binary trees

![](img/0b1a45d6f24e03accf8c3b950de16661_695_0.png)

are different trees, even though they consist of the same nodes. In both cases, the node labeled B is a child of the root node labeled A, but it is a left child in the first tree and a right child in the second.

The fact that the nodes in a binary tree have a defined geometrical relationship makes it convenient to represent ordered collections of data using binary trees. The most common application uses a special class of binary tree called a binary search tree, which is defined by the following properties:

- 1. Every node contains—possibly in addition to other data—a special value called a key that defines the order of the nodes.
- 2. Key values are unique, in the sense that no key can appear more than once in the tree.
- 3. At every node in the tree, the key value must be greater than all the keys in the subtree rooted at its left child and less than all the keys in the subtree rooted at its right child.

Although this definition is formally correct, it almost certainly seems confusing at first glance. To make sense of the definition and begin to understand why constructing a tree that meets these conditions might be useful, it helps to go back and look at a specific problem for which binary search trees represent a potential solution strategy.

## The motivation behind binary search trees

In Chapter 15, one of the strategies proposed for representing maps—before the hashing algorithm made other options seem less attractive—was to store the key-value pairs in an array. This strategy has a useful computational property: if you keep the keys in sorted order, you can write an implementation of `get` that runs in $O(\log N)$ time. All you need to do is employ the binary search algorithm, which was introduced in Chapter 7. Unfortunately, the array representation does not offer any equally efficient way to code the `put` function. Although `put` can use binary search to determine where any new key fits into the array, maintaining the sorted order requires $O(N)$ time because each subsequent array element must be shifted to make room for the new entry.

This problem brings to mind a similar situation that arose in Chapter 13. When arrays were used to represent the editor buffer, inserting a new character was a linear-time operation. In that case, the solution was to replace the array with a linked list. Is it possible that a similar strategy would improve the performance of `put` for the map? After all, inserting a new element into a linked list—as long as you have a pointer to the cell prior to the insertion point—is a constant-time operation.

The trouble with linked lists is that they do not support the binary search algorithm in any efficient way. Binary search depends on being able to find the middle element in constant time. In an array, finding the middle element is easy. In a linked list, the only way to do so is to iterate through all the link pointers in the first half of the list.

To get a more concrete sense of why linked lists have this limitation, suppose that you have a linked list containing the names of Walt Disney’s seven dwarves:

![](img/0b1a45d6f24e03accf8c3b950de16661_696_0.png)

The elements in this list appear in lexicographic order, which is the order imposed by their internal character codes.

Given a linked list of this sort, you can easily find the first element, because the initial pointer gives you its address. From there, you can follow the link pointer to find the second element. On the other hand, there is no easy way to locate the element that occurs halfway through the sequence. To do so, you have to walk through each chain pointer, counting up to N/2. This operation requires linear time, which completely negates the efficiency advantage of binary search. If binary search is to offer any improvement in efficiency, the data structure must enable you to find the middle element quickly.

Although it might at first seem silly, it is useful to consider what happens if you simply point at the middle of the list instead of the beginning:

![](img/0b1a45d6f24e03accf8c3b950de16661_697_0.png)

In this diagram, you have no problem at all finding the middle element. It's immediately accessible through the list pointer. The problem, however, is that you've thrown away the first half of the list. The pointers in the structure provide access to Grumpy and any name that follows it in the chain, but there is no longer any way to reach Bashful, Doc, and Dopey.

If you think about the situation from Grumpy's point of view, the general outline of the solution becomes clear. What you need is to have two chains emanating from the Grumpy cell: one that consists of the cells whose names precede Grumpy and another for the cells whose names follow Grumpy in the alphabet. In the conceptual diagram, all you need to do is reverse the arrows:

![](img/0b1a45d6f24e03accf8c3b950de16661_697_1.png)

Each of the strings is now accessible, and you can easily divide the entire list in half.

At this point, you need to apply the same strategy recursively. The binary search algorithm requires you to find the middle of not only the original list but its sublists as well. You therefore need to restructure the lists that precede and follow Grumpy, using the same decomposition strategy. Every cell that points in two directions: to the midpoint of the list that precedes it and to the midpoint of the list that follows it. Applying this process transforms the original list into the following binary tree:

![](img/0b1a45d6f24e03accf8c3b950de16661_697_2.png)

The most important feature about this particular style of binary tree is that it is ordered. For any particular node in the tree, the string it contains must follow all the strings in the subtree descending to the left and precede all strings in the subtree to the right. In this example, Grumpy comes after Bashful, Doc, and Dopey but before Sleepy, Happy, and Sneezy. The same rule applies at each level, so the node containing Doc comes after the Bashful node but before the Dopey node.

The formal definition of a binary search tree, which appears at the end of the preceding section, ensures that every node in the tree obeys this ordering rule.

## Finding nodes in a binary search tree

The fundamental advantage of a binary search tree is that you can use the binary search algorithm to find a particular node. Suppose, for example, that you are looking for the node containing the string Happy in the tree diagram shown at the end of the preceding section. The first step is to compare Happy with Grumpy, which appears at the root of the tree. Since Happy comes after Grumpy in lexicographic order, you know that the Happy node, if it exists, must be in the right subtree. The next step, therefore, is to compare Happy and Sleepy. In this case, Happy comes before Sleepy and must therefore be in the left subtree of this node. That subtree consists of a single node, which contains the correct name.

Because trees are recursive structures, it is easy to code the search algorithm in its recursive form. For concreteness, let's suppose that the type definition for BSTNode looks like this:

```
struct BSTNode {
  string key;
  BSTNode *left, *right;
};
```

Given this definition, you can easily write a function findNode that implements the binary search algorithm, as follows:

```
BSTNode *findNode(BSTNode *t, string key) {
  if (t == NULL) return NULL;
  if (key == t->key) return t;
  if (key < t->key) {
    return findNode(t->left, key);
  } else {
    return findNode(t->right, key);
  }
}
```

If the tree is empty, the desired node is clearly not there, and findNode returns the value NULL as a sentinel indicating that the key cannot be found. If the tree is not equal to NULL, the implementation checks to see whether the desired key matches the one in the current node. If so, findNode returns a pointer to the current node. If the keys do not match, findNode proceeds recursively, looking in either the left or right subtree depending on the result of the key comparison.

