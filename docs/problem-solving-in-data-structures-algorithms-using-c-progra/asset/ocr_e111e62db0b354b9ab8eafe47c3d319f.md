```
int StackPop2 (Stack* stk)
{
    if (stk->top2 < MAX_SIZE)
    {
        int value = stk->data[stk->top2++];
        printf ("%d is being popped from Stack 2\n", value);
        return value;
    }
    else
    {
        printf ("Stack Empty! Cannot Pop\n");
    }
    return INT_MIN;
}
```

Analysis: Same array is used to implement two stack. First stack is filled from the beginning of the array and second stack is filled from the end of the array. Overflow and underflow conditions need to be taken care of carefully.

# Stock Span Problem

![](bbox=[0.292, 0.622, 0.702, 0.852])