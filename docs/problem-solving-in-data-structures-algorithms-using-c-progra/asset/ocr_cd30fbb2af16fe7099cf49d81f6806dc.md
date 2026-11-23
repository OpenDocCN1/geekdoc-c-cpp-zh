Given a stack how to reverse the elements of the stack without using any other data-structure. You cannot use another stack too.
Time Complexity and Space Complexity is wrong, it is O(n) for both cases.

Hint: Use recursion (system stack.) When you go inside the stack pop elements from stack in each subsequent call until stack is empty. Then push these elements one by one when coming out of the recursion. The elements will be reversed.

# Example 8.12:

```
void reverseStack(Stack* stk)
{
    int data;
    if (StackIsEmpty(stk))
        return;
    data = StackPop(stk);
    reverseStack(stk);
    insertAtBottom(stk, data);
}
```

# Insert At Bottom

# Example 8.13:

```
void insertAtBottom(Stack* stk, int value)
{
    if (StackIsEmpty(stk))
        StackPush(stk, value);
    else
    {
        int temp = StackPop(stk);
        insertAtBottom(stk, value);
        StackPush(stk, temp);
    }
}
```