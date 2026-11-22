# FIGURE A.5 (continued)

```
/*
 * The value in c is placed on top of the stack implemented as
 * a linked list of nodes accessed through top_stackpp
 */
void
push(stack_node_t **top_stackpp, /* input/output - stack     */
     stack_element_t c)          /* input     - element to add */
{
    stack_node_t *newp;          /* pointer to new stack node */

    /* Creates and defines new node */
    newp = (stack_node_t *)malloc(sizeof (stack_node_t));
    newp->element = c;
    newp->restp = *top_stackpp;

    /* Sets stack top pointer to point to new node */
    *top_stackpp = newp;
}
```

```
/* Removes and frees top node of stack, returning character value
 * stored there.
 *
 * Pre:  the stack is not empty
 */
stack_element_t
pop(stack_node_t **top_stackpp)  /* input/output - stack     */
{
    stack_node_t *to_free;       /* pointer to node removed  */
    stack_element_t ans;         /* value at top of stack    */

    to_free = *top_stackpp;      /* saves pointer to node    */
                                 /* being deleted            */
    ans = to_free->element;      /* retrieves value to return*/
    *top_stackpp = to_free->restp; /* deletes top node       */
    free(to_free);               /* deallocates space        */

    return (ans);
}
```