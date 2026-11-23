```
2.  {
3.      int sum;
4.      int left, right;
5.
6.      if(root == NULL)
7.          return 0;
8.
9.      left = sumAllBT(root->lChild);
10.     right = sumAllBT(root->rChild);
11.
12.     sum = left + right + root->value;
13.
14.     return sum;
15. }
```

# Iterative Pre-order

Solution: In place of using system stack in recursion, we can traverse the tree using stack data structure.

# Example 10.27:

```
1.  #define maxStackSize 100
2.  void iterativePreorder(treePtr root)
3.  {
4.      struct structStack {
5.          treePtr ptr;
6.          int visited;
7.      };
8.      treePtr tempRoot=NULL;
9.      int tempVisit=0;
10.     structStack stack[maxStackSize];
11.     int top=1;
12.     stack[top].ptr=root;
13.     stack[top].visited=0;
14.     while(top)
15.     {
16.         tempRoot=stack[top].ptr;
```