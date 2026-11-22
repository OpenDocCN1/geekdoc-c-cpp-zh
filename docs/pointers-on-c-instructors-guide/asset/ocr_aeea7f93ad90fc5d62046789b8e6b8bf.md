```
```c
** Check the validity of the subtrees.
/*
if( !check_bst_subtree( node->left, min, node->value - 1 ) ||
    !check_bst_subtree( node->right, node->value + 1, max ) )
    return FALSE;

return TRUE;
}

/*
** Check the validity of a binary search tree.
*/
int
check_bst_tree()
{
    return check_bst_subtree( tree, INT_MIN, INT_MAX );
}
```
```

Solution 17.7

chk_bst.c

8. This is difficult, but recursion helps considerably.

```
```c
/* Delete a node from an arrayed binary search tree
*/
void
delete( TREE_TYPE value )
{
    int     current;
    int     left;
    int     right;
    int     left_subtree_empty;
    int     right_subtree_empty;

    /** First, locate the value.  It must exist in the tree or this routine
    ** will abort the program.
    */
    current = 1;

    while( tree[ current ] != value ) {
        if( value < tree[ current ] )
            current = left_child( current );
        else
            current = right_child( current );
        assert( current < ARRAY_SIZE );
        assert( tree[ current ] != 0 );
    }

    /** We've found the value.  If it is a leaf, simply set it to zero.
    ** Otherwise, if its left subtree is not empty, replace the node's value
```
```

Solution 17.8

continued...