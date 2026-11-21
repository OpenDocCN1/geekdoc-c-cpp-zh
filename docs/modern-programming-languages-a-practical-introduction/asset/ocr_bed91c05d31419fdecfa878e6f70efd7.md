```
datatype 'data tree =
Empty |
Node of 'data tree * 'data * 'data tree;
```

**Exercise 10** A complete binary tree is one in which every Node has either two Empty children or two Node children, but not one of each. Write a function isComplete of type 'a tree -> bool that tests whether a tree is complete. (Use the tree definition from Exercise 9.)

**Exercise 11** A binary search tree is a binary tree with special properties. It may be Empty. It may be a Node containing a left subtree, a data item x, and a right subtree. In this case all the data items in the tree are different, all the items in the left subtree are smaller than x, all the items in the right subtree are greater than x, and the left and right subtrees are also binary search trees. Write a function makeBST of type 'a list -> ('a * 'a -> bool) -> 'a tree that organizes the items in the list into a binary search tree. The tree need not be balanced. You may assume that no item in the list is repeated.

**Exercise 12** Write a function searchBST of type 'a tree -> (('a * 'a -> bool) -> 'a -> bool) -> 'a -> bool that searches a binary search tree for a given data element. (Refer to Exercise 11 for the definition of a binary search tree.) You should not search every node in the tree, but only those nodes that, according to the definition, might contain the element you are looking for.

# Further Reading

This excellent introductory book on ML has already been mentioned:

+   Ullman, Jeffrey D. Elements of ML Programming. Upper Saddle River, NJ: Prentice Hall, 1998.

This ML book is somewhat more advanced:

+   Paulson, Larry C. ML for the Working Programmer. New York: Cambridge University Press, 1996.

If you liked ML, you may also be interested in other functional languages. Two important ones are Lisp and Haskell. Lisp is the oldest of the functional languages and is still widely used for artificial-intelligence research. This book does not focus on AI, but gives a variety of examples of Lisp code: