```
}
/**
 * pop
 */
void
pop( size_t stack )
{
    assert( !is_empty( stack ) );
    stacks[ stack ].top_element -= 1;
}

/**
 * top
 */
STACK_TYPE top( size_t stack )
{
    assert( !is_empty( stack ) );
    return stacks[ stack ].stack[ stacks[ stack ].top_element ];
}

/**
 * is_empty
 */
int
is_empty( size_t stack )
{
    assert( stack < N_STACKS );
    assert( stacks[ stack ].size > 0 );
    return stacks[ stack ].top_element == -1;
}

/**
 * is_full
 */
int
is_full( size_t stack )
{
    assert( stack < N_STACKS );
    assert( stacks[ stack ].size > 0 );
    return stacks[ stack ].top_element == stacks[ stack ].size - 1;
}
```

# Solution 17.4b

d_10stak.c

+   5. Because two subtrees might have to be traversed, a recursive function is appropriate. This function is for the linked implementation.

```
/**
 * Count the number of nodes in a linked binary search tree.
 */
```

# Solution 17.5

continued ...