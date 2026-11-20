```
while ((current != nullptr) || (!stack.isEmptyStack()))
{
    if (current != nullptr)
    {
        cout << current->info << " ";
        stack.push(current);
        current = current->lLink;
    }
    else
    {
        current = stack.top();
        stack.pop();
        current = current->rLink;
    }
} cout << endl;
} //end nonRecursivePreorderTraversal
```

# Nonrecursive Postorder Traversal

In a postorder traversal of a binary tree, for each node, first the left subtree is visited, then the right subtree is visited, and then the node is visited. As in the case of an inorder traversal, in a postorder traversal, the first node visited is the leftmost node of the binary tree. Because—for each node—the left and right subtrees are visited before visiting the node, we must indicate to a node whether the left and right subtrees have been visited. After visiting the left subtree of a node and before visiting the node, we must visit its right subtree. Therefore, after returning from a left subtree, we must tell the node that the right subtree needs to be visited, and after visiting the right subtree, we must tell the node that it can now be visited. To do this, other than saving a pointer to the node (to get back to the right subtree and to the node itself), we also save an integer value of 1 before moving to the left subtree and an integer value of 2 before moving to the right subtree. Whenever the stack is popped, the integer value associated with that pointer is popped as well. This integer value tells whether the left and right subtrees of a node have been visited.

The general algorithm is:

+   1. current = root; //start the traversal at the root node
+   2. v = 0;
+   3. if current is nullptr
+      The binary tree is empty
+   4. if Current is not nullptr
+      a. push current onto stack;
+      b. push 1 onto stack;
+      c. current = current->lLink;
+      d. while (stack is not empty)
+         if (current is not nullptr and v is 0)