If t is NULL, insertNode creates a new node, initializes its fields, and then replaces the NULL pointer in the existing structure with a pointer to the new node. If t is not NULL, insertNode compares the new key with the one stored at the root of the tree t. If the keys match, the key is already in the tree and no further operations are required. If not, insertNode uses the result of the comparison to determine whether to insert the key in the left or the right subtree and then makes the appropriate recursive call.

Because the code for insertNode seems complicated until you've seen it work, it makes sense to go through the process of inserting a few keys in some detail. Suppose, for example, that you have declared and initialized an empty tree as follows:

```
BSTNode *dwarfTree = NULL;
```

These statements create a local variable dwarfTree that lives in the stack frame of the function that contains its declaration, as illustrated by the following diagram:

![](bbox=[0.26, 0.405, 0.68, 0.465])

What happens if you then call

```
insertNode (dwarfTree, "Grumpy") ;
```

starting with this initial configuration in which dwarfTree is empty? In the frame for insertNode, the variable t is a reference parameter bound to the variable dwarfTree in the caller. The stack at the beginning of this call therefore looks like this:

![](bbox=[0.47, 0.61, 0.68, 0.71])

The first step in the code checks if t is set to NULL, which is true is this case, so it executes the body of the if statement, which begins with the line

```
t = new BSTNode ;
```