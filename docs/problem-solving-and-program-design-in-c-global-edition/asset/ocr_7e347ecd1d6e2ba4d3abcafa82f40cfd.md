For function `delete`, we need to traverse the list until we find the node to delete. Always on the lookout for an opportunity to reuse code previously developed and tested, we might expect that our function `search` from Fig. 13.22 would provide a good starting point. Let's consider the result of applying the algorithm of `search`'s for loop to our longest ordered list in search of the value 6 to delete.

```
for (cur_nodep = headp;
 cur_nodep != NULL && cur_nodep->digit != target;
 cur_nodep = cur_nodep->restp) {
```

At loop exit, our memory status will be

![](bbox=[0.263, 0.313, 0.882, 0.523])

This memory status is a good news/bad news situation. The good news is that we did find the node to delete. The bad news is that we have no way of accessing the node whose `restp` component will need to be changed to carry out the deletion! Clearly, what we really need to search for is not the node we wish to delete, but rather the node that *precedes* the node we wish to delete. This immediately suggests that deleting the list's *first* node is a special case, leading us to the initial algorithm that follows.

# Initial Algorithm for delete

+   1. if target is found in the list's first node
+   2. Copy headp into to_free.
+   3. Change headp to point to rest of list.
+   4. Free to_free's memory block.
+   5. Decrement list size.
+   6. Set is_deleted to 1.
+   else
+   7. Initialize cur_nodep to frontp and traverse list as long as the node cur_nodep accesses is not the last in the list, and the node after it does not contain the target.