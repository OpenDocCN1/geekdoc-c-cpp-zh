```
5.     if(root->lChild && maxValue(root->lChild) > root->value )
6.         return 0;
7.     if(root->rChild && minValue(root->rChild) <= root->value )
8.         return 0;
9.     return (isBST(root->lChild) && isBST(root->rChild));
10. }
```

# **Complexity Analysis:** Time Complexity: **O(n^2)**, Space Complexity: **O(n)**

The above solution is correct but it is not efficient as same tree nodes are traversed many times.

**Solution:** Another better solution will be the one in which we will look into each node only once. This is done by narrowing the range. We will be using an isBSTUtil() function which take the max and min range of the values of the nodes. The initial value of min and max will be INT_MIN and INT_MAX.

# **Example 10.42:**

```
1. int isBSTUtil(treePtr root, int min, int max)
2. {
3.     if(!root)
4.         return 1;
5.
6.     if(root->value < min || root->value > max)
7.         return 0;
8.
9.     return isBSTUtil(root->lChild, min, root->value) &&
10. isBSTUtil(root->rChild,root->value+1, max);
11. }
12.
12. int isBST(treePtr root)
13. {
14.     return isBSTUtil(root, INT_MIN, INT_MAX);
15. }
```