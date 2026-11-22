
## FIGURE 13.36 Function delete Using Recursive Helper Function

```
/*
 * Deletes first node containing the target key from an ordered list.
 * Returns 1 if target found and deleted, 0 otherwise.
 */
int
delete(ordered_list_t *listp, /* input/output - ordered list */
       int target) /* input - key of node to delete */
{
   int is_deleted;

   listp->headp = delete_ordered_node(listp->headp, target,
                                      &is_deleted);

   if (is_deleted)
      --(listp->size);

   return (is_deleted);
}
```

### Algorithm for delete_ordered_node

- 1. if listp is NULL
  - 2. Set is_deleted output parameter to 0. /* simple case 1 */
  - 3. Set ansp to NULL.
- else if first node contains target /* simple case 2 */
  - 4. Set is_deleted output parameter to 1.
  - 5. Copy listp into to_free.
  - 6. Set ansp to rest pointer of first node.
  - 7. Free memory block accessed by to_free.
- else if key in first node > target key /* simple case 3 */
  - 8. Set is_deleted output parameter to 0.
  - 9. Copy listp into ansp.
- else /* recursive step */
  - 10. Copy listp into ansp.
  - 11. Use a recursive call to delete target from rest of list and store result in rest pointer of first node.
- 12. Return ansp.

Figure 13.37 shows an implementation of this algorithm. We will leave our print_list function as an exercise for you to do.

## FIGURE 13.37 Recursive Helper Function delete_ordered_node

```
/*
 * If possible, deletes node containing target key from list whose first
 * node is pointed to by listp, returning pointer to modified list and
 * freeing deleted node. Sets output parameter flag to indicate whether or
 * not deletion occurred.
 */
list_node_t *
delete_ordered_node(list_node_t *listp,
                    /* input/output - list to modify */
                   int target,
                   /* input - key of node to delete */
                   int *is_deletedp)
/* output - flag indicating
   whether or not target node
   found and deleted */
{
   list_node_t *to_free, *ansp;

   /* if list is empty - can't find target node  - simple case 1 */
   if (listp == NULL) {
      *is_deletedp = 0;
      ansp = NULL;
   }

   /* if first node is the target, delete it  - simple case 2 */
   else if (listp->key == target) {
      *is_deletedp = 1;
      to_free = listp;
      ansp = listp->restp;
      free(to_free);
   }

   /* if past the target value, give up  - simple case 3 */
   else if (listp->key > target) {
      *is_deletedp = 0;
      ansp = listp;
   }

   /* in case target node is farther down the list,  - recursive step
      have recursive call modify rest of list and then return list */
   else {
      ansp = listp;
      ansp->restp = delete_ordered_node(listp->restp, target,
                                       is_deletedp);
   }

   return (ansp);
}
```

## EXERCISES FOR SECTION 13.7

### Self-Check

- 1. Compare the original call to `delete_ordered_node` (from function `delete`) `listp->headp = delete_ordered_node(listp->headp, target, &is_deleted);` and the recursive call to the same function `ansp->restp = delete_ordered_node(listp->restp, target, &is_deletedp);` Why does one call apply the address-of operator to the third argument and the other does not?

- 2. Modify helper function `insert_in_order` so that it will not insert a duplicate key. Use an output parameter to signal the success or failure of the insertion.

### Programming

- 1. Write the `print_list` function called by the program in Fig. 13.32.

- 2. Write a function `retrieve_node` that returns a pointer to the node containing a specific key. The function should take a single `ordered_list_t` input parameter. If the desired node is not found, `retrieve_node` should return the `NULL` pointer.

## 13.8 Binary Trees

- **root node**: the first node in a binary tree
- **leaf node**: a binary tree node with no successors
- **left subtree**: the part of a tree pointed to by the left pointer of the root node
- **right subtree**: the part of a tree pointed to by the right pointer of the root node

We can extend the concept of linked data structures to structures containing nodes with more than one pointer field. One such structure is a binary tree (or tree) whose nodes contain two pointer fields. Because one or both pointers can have the value NULL, each node in a binary tree can have 0, 1, or 2 successor nodes.

## FIGURE 13.38 Binary Trees

![](img/944e01ebbdc28f505e9d5f582696b394_770_0.png)

is FOX; the node containing DOG is the root of the left subtree of the tree whose root is DOG; the node containing CAT is the root of the left subtree of the tree whose root is DOG; the node containing CAT is a leaf node because both its subtrees are empty trees.

A binary tree resembles a family tree, and the relationships among its members are described using the same terminology as for a family tree. In Fig. 13.38 the node containing HEN is the parent of the nodes containing HAT and HOG. Similarly, the nodes containing HAT and HOG are siblings, because they are both children of the same parent. The root of a tree is an ancestor of all other nodes in the tree, and they in turn are descendants of the root node.

For simplicity, we did not show the pointer fields in Fig. 13.38. Be aware that each node has two pointer fields and that the nodes in (b) containing integers 45 and 42 are stored as follows.

![](img/944e01ebbdc28f505e9d5f582696b394_770_1.png)

### Binary Search Tree

In the rest of this section, we focus our attention on a particular kind of binary tree called a binary search tree—a tree structure that stores data in such a way that they can be retrieved very efficiently. Every item stored in a binary search tree has a unique key.

A binary search tree is either empty or has the property that the item in its root has a larger key than each item in its left subtree and a smaller key than each item in its right subtree. Also, its left and right subtrees must be binary search trees.

The trees in Fig. 13.38 are examples of binary search trees; each node has a single data field that is its key. For tree (a), the string stored in every node is alphabetically larger than all strings in its left subtree and alphabetically smaller than all strings in its right subtree. For tree (b), the number stored in every node is larger than all numbers in its left subtree and smaller than all numbers in its right subtree. Notice that this must be true for every node in a binary search tree, not just the root node. For example, the number 40 must be smaller than both numbers stored in its right subtree (45, 42).

### Searching a Binary Search Tree

Next, we explain how to search for an item in a binary search tree. To find a particular item, say e1, we compare e1's key to the root item's key. If e1's key is smaller, we know that e1 can only be in the left subtree so we search it. If e1's key is larger, we search the root's right subtree. We now write this recursive algorithm in pseudocode; the first two cases are simple cases.

### Algorithm for Searching a Binary Search Tree

- 1. if the tree is empty
  - 2. The target key is not in the tree.
- else if the target key is in the root item
  - 3. The target key is found in the root item.
- else if the target key is smaller than the root's key
  - 4. Search the left subtree.
- else
  - Search the right subtree.

Figure 13.39 traces the search for 42 in a binary search tree containing integer keys. The pointer labeled Root indicates the root node whose key is being compared to 42 at each step. The colored arrows show the search path. The search proceeds from the top (node 35) down to the node containing 42.

### Building a Binary Search Tree

Before we can retrieve an item from a binary search tree, we must, of course, build the tree. This process requires that we scan a collection of data items that is in no particular order and insert each one individually, making sure that the expanded tree is a binary search tree. A binary search tree builds from the root node down, so we must store the first data item in the root node. To store each subsequent data item, we must find the appropriate node to be its parent, attach a new node to the parent, and then store that data item in the new node.

When inserting an item, we must search the existing tree to find that item's key or to locate its parent node. If our search is successful, the item's key is already in
