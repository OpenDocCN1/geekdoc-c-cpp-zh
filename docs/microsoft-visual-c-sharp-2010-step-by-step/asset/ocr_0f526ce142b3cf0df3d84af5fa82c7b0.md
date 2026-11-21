![](bbox=[0.196, 0.078, 0.747, 0.375])

The real power of binary trees becomes evident when you use them for sorting data. If you start with an unordered sequence of objects of the same type, you can construct an ordered binary tree and then walk through the tree to visit each node in an ordered sequence. The algorithm for inserting an item I into an ordered binary tree T is shown here:

```
If the tree, T, is empty
Then
    Construct a new tree T with the new item I as the node, and empty left and right subtrees
Else
    Examine the value of the current node, N, of the tree, T
    If the value of N is greater than that of the new item, I
    Then
        If the left subtree of T is empty
        Then
            Construct a new left subtree of T with the item I as the node, and empty left and right subtrees
        Else
            Insert I into the left subtree of T
        End If
    Else If
        If the right subtree of T is empty
        Then
            Construct a new right subtree of T with the item I as the node, and empty left and right subtrees
        Else
            Insert I into the right subtree of T
        End If
    End If
End If
End If
```