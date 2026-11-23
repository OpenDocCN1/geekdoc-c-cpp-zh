# Stack using Array (Growing capacity implementation)

In the above dynamic array implementation of a stack. Make the capacity of stack variable so that when it is nearly filled, then double the capacity of the stack.

# Example 8.3:

```
void StackPush(Stack* stk, int value)
{
    if(stk->top < stk->max - 1)
    {
        stk->top++;
        stk->data[stk->top] = value;
        printf("value push : %d \n", value);
    }
    else
    {
        stk->max = stk->max * 2;
        stk->data = (int*)realloc(stk->data, stk->max * sizeof(int));
        printf("stack size doubled");
        StackPush(stk, value);
    }
}
```

# Analysis:

Line 12: In this line, we are doubling the max capacity variable of the stack.

Line 13: Size of the memory is reallocated to a bigger value in this line. The realloc function is used to increase or decrease the size of memory allocated. All the data on the stack is copied into the new location.

Line 15: finally the StackPush() function is called recursively to push the value into the increased capacity stack.