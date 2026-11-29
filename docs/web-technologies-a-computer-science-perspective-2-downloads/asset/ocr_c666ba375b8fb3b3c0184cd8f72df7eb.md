a method, but also as a constructor. That is, every JavaScript function you declare is also automatically a constructor. Therefore, the BTNode() function declared at the beginning of Figure 4.13 can be used as a constructor, even though its declaration is no different than any other function declaration.

You tell the scripting engine that you want to call a function as a constructor by prefixing the call with the new keyword. Thus, in the statements initializing node1 and node2, we are calling BTNode() as a constructor rather than as a standard function. When a function is called as a constructor, the scripting engine automatically creates an empty object and associates the this keyword with this object within the body of the function. This is why we do not need to explicitly create an object in the BTNode() function as we did in the earlier makeBTNode() function. This is also why we use the keyword this in the assignment statements in the body of BTNode().

Finally, although the BTNode() function does not return a value, each new expression used to call this function as a constructor will return as its value the object that was automatically created by the scripting engine and initialized by the code in the body of BTNode(). So, as before, the output of this program will show that the first node is not a leaf and the second is.

Thus, although JavaScript does not have a class concept exactly like that found in Java and C++, we see that the constructor mechanism can be used to provide somewhat similar functionality. In fact, when we construct an object in JavaScript using new, the constructed object is known as an instance of the function (object) used as the constructor. In the preceding example, we could call node1 and node2 instances of BTNode. The JavaScript instanceof operator can be used to test whether one object is an instance of another object. For example, adding the code

```
// Test that node1 is an instance of BTNode
window.alert("node1 is instance of BTNode: " +
(node1 instanceof BTNode));
```

to the end of the BTNode.js file produces the output node1 is instance of BTNode: true.

# 4.10.7 Example: Binary Tree

We'll end this section on JavaScript objects by writing code for creating and using a simple binary search tree. Recall that in a binary tree, every node has a left and a right child, although either or both children may be empty (null). In a binary search tree, each node N has the property that all values (if any) stored in nodes in the left subtree of N are smaller than N's value, and all values stored in its right subtree are larger than N's value. Therefore, we can search to see whether or not a value is stored in such a tree by first comparing the search value with the root node's value. If the values match, we're done. Otherwise, if the search value is smaller than the root value, we continue our search in the left subtree, because we know that the search value must be there if it is in the tree at all. Similarly, we need only search the right subtree if the search value is larger than the root value.

Figures 4.14 and 4.15 show JavaScript code for a constructor function SearchTree() that creates a binary search tree object having methods insert() and search(). The