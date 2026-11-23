```
10.     printf("%d ", temp->value);
11.     if(temp->lChild)
12.         que.push(temp->lChild);
13.     if(temp->rChild)
14.         que.push(temp->rChild);
15.     }
16. }
```

Complexity Analysis: Time Complexity: O(n), Space Complexity: O(n)

# Print Depth First without using the recursion / system stack.

Solution: Depth first traversal of the tree is done using recursion by using system stack. The same can be done using stack. In the start, root node pointer is added to the stack. The whole tree is traversed until the stack is empty. In each iteration, an element is popped from the stack its value is printed to screen. Then right child and then left child of the node is added to stack.

# Example 10.6:

```
1.     void printDepthFirst(treePtr root)
2.     {
3.         std::stack<treePtr> st;
4.         treePtr temp;
5.         st.push(root);
6.         while(!st.empty() )
7.         {
8.             temp=st.top();
9.             st.pop();
10.            printf(" %d ", temp->value);
11.            if(temp->rChild)
12.                st.push(temp->rChild);
13.            if(temp->lChild)
14.                st.push(temp->lChild);
15.        }
16.    }
```