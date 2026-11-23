and return the Nth PreOrder index node.

# Example 10.8:

```
1. treePtr NthPreOrder(treePtr root, int index)/\* pre order \*/
2. {
3. static int counter=0;
4. treePtr temp=NULL;
5. if(root)
6. {
7. counter ++;
8. if(counter == index)
9. {
10. printf(" %d ", root->value);
11. return root;
12. }
13. temp=NthPreOrder(root->lChild,index);
14. if(temp)
15. return temp;
16. temp=NthPreOrder(root->rChild,index);
17. if(temp)
18. return temp;
19. }
20. return NULL;
21. }
```

**Complexity Analysis:** Time Complexity: **O(n)**, Space Complexity: **O(n)**

# Nth Post Order

**Solution:** We want to print the node that will be at the nth index when we print the tree in post order traversal. Therefore, we keep a counter to keep track of the index, but at this time, we will increment the counter after left child and right child traversal. When the counter is equal to index, we print the value and return the nth post order node.

# Example 10.9