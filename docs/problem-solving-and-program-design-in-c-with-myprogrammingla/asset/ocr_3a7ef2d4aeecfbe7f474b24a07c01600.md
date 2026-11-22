In Fig. 13.41, we show an implementation of our algorithm for insertion in a binary tree. The main function repeatedly scans integers and calls tree_insert to insert them in a binary search tree. In this implementation we define a macro that formalizes a standard pattern in dynamic allocation of nodes. If we are allocating a node of type node_t, we always cast the pointer to type node_t *. Using the macro

```
#define TYPED_ALLOC(type) (type *)malloc(sizeof (type))
```

we could give nodep the desired value simply by writing:

```
nodep = TYPED_ALLOC(node_t);
```

Function main displays the resulting ordered list after each insertion by calling function tree_inorder. Next, we study an algorithm that could be the basis of this display function.

# FIGURE 13.41 Creating a Binary Search Tree

```
/*
 * Create and display a binary search tree of integer keys.
 */
#include <stdio.h>
#include <stdlib.h>

#define TYPED_ALLOC(type) (type *)malloc(sizeof (type))

typedef struct tree_node_s {
   int key;
   struct tree_node_s *leftp, *rightp;
} tree_node_t;

tree_node_t *tree_insert(tree_node_t *rootp, int new_key);
void tree_inorder(tree_node_t *rootp);

int
main(void)
{
   tree_node_t *bs_tree; /* binary search tree */
   int data_key; /* input - keys for tree */
   int status; /* status of input operation */

   bs_tree = NULL; /* Initially, tree is empty */
```