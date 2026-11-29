# PROBLEM: FIND THE LARGEST VALUE IN A BINARY TREE

Write a function that, when given a binary tree where each node holds an integer, returns the largest integer in the tree.

Applying the general plan to this specific problem results in the following steps:

+   1. If the root of the tree has no children, return the value in the root. Otherwise ...
+   2. Make a recursive call to find the largest value in the left subtree.
+   3. Make a recursive call to find the largest value in the right subtree.
+   4. Inspect the value in the root node.
+   5. Return the largest of the values in the previous three steps.

With those steps in mind, we can directly write the code for the solution:

```
```cpp
int maxValue(treePtr root) {
① if (root == NULL) return 0;
② if (root->right == NULL && root->left == NULL)
    return root->data;
③ int leftMax = maxValue(root->left);
④ int rightMax = maxValue(root->right);
⑤ int maxNum = root->data;
    if (leftMax > maxNum) maxNum = leftMax;
    if (rightMax > maxNum) maxNum = rightMax;
    return maxNum;
}
```
```

Notice how the minimal tree for this problem is a single node ① (although the empty-tree case is covered for safety ②). This is because the question we are asking can only be meaningfully answered with at least one data value. Consider the practical problem if we tried to make the empty tree the base case. What value could we return? If we return zero, we implicitly require some positive values in the tree; if all of the values in the tree are negative, zero will be erroneously returned as the largest value in the tree. We might solve this problem by returning the lowest (most negative) possible integer, but then we would have to be careful adapting the code for other numeric types. By making a single node the base case, we avoid this decision altogether. The rest of the code is straightforward. We use recursion to find the maximum values in the left ③ and right subtrees ④. Then we find the largest of the three values (value at root, largest in left subtree, largest in right subtree) using a variant of the "King of the Hill" algorithm we've been using throughout this book ⑤.