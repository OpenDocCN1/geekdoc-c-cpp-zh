# FIGURE 13.25 (continued)

```
void
push(stack_t
    *sp, /* input/output - stack */
    stack_element_t c) /* input - element to add */
/* {
    stack_node_t *newp; /* pointer to new stack node */
/* Creates and defines new node */
newp = (stack_node_t *)malloc(sizeof(stack_node_t));
newp->element = c;
newp->restp = sp->topp;
/* Sets stack pointer to point to new node */
sp->topp = newp;
}
/* Removes and frees top node of stack, returning character value
* stored there.
*
* Pre: the stack is not empty
*/
stack_element_t
pop(stack_t *sp) /* input/output - stack */
/* {
    stack_node_t *to_free; /* pointer to node removed */
    stack_element_t ans; /* value at top of stack */
    to_free = sp->topp; /* saves pointer to node being deleted */
    ans = to_free->element; /* retrieves value to return */
    sp->topp = to_free->restp; /* deletes top node */
    free(to_free); /* deallocates space */
    return (ans);
}
Emptying stack:
/
C
+
2
```

Function push allocates a new stack node, storing the pointer to the current stack in the new node’s restp component and setting the stack top to point to the new node.