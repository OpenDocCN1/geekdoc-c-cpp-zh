call to the next? Nothing can change in that case, except through global variables, which, as stated earlier, are to be avoided. If nothing changes, there’s no way for the recursion to progress or terminate.

The way around this problem is to write the recursive function first, conceptualizing it as a function outside of a class. In other words, we’ll write this function to count the leaves in a binary tree in the same style we wrote the function to find the largest value in a binary tree. The one parameter we need to pass is a pointer to our node structure.

This gives us another opportunity to employ the BRI. What is the question Q in this case? It is, how many leaves are in the tree? Applying the general plan for recursively processing binary trees to this specific problem results in the following:

+   1. If the root of the tree has no children, then the tree has one node total. That node is a leaf by definition, so return 1. Otherwise ...
+   2. Make a recursive call to count the leaves in the left subtree.
+   3. Make a recursive call to count the leaves in the right subtree.
+   4. In this case, there is no need to inspect the root node because if we get to this step, there is no way the root is a leaf. So ...
+   5. Return the sum of steps 2 and 3.

Translating this plan into code results in this:

```
struct binaryTreeNode {
  int data;
  treeNode * left;
  treeNode * right;
};
typedef binaryTreeNode * treePtr;
int countLeaves(treePtr rootPtr) {
  if (rootPtr == NULL) return 0;
  if (rootPtr->right == NULL && rootPtr->left == NULL)
    return 1;
  int leftCount = countLeaves(rootPtr->left);
  int rightCount = countLeaves(rootPtr->right);
  return leftCount + rightCount;
}
```

As you can see, the code is a direct translation of the plan. The question is, how do we get from this independent function to something we can use in the class? This is where the unwary programmer could easily get into trouble, thinking that we need to use a global variable or make the root pointer public. But we don’t need to do that; we can keep everything inside the class. The trick is to use a wrapper function. First, we put the independent function, with the treePtr parameter, in the private section of our class. Then, we write a public function, the wrapper function, which will “wrap” the private function.