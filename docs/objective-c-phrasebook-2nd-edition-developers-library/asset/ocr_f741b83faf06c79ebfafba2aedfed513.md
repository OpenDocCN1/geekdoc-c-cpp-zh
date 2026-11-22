this behavior by declaring the variable with the __block qualifier. The implementation of this is very complicated. The variable is moved from the stack into a reference counted bit of code in heap memory. This means that every reference to it will refer to the same variable. The blockCapture.m example demonstrates this. The blockCapture.m function that creates two, linked, counters.

```
typedef int(^counter_t)(void);

void linkedCounters(counter_t *a, counter_t *b)
{
    __block int c = 0;

    *a = ^(void) { return c++; };
    *b = ^(void) { return ++c; };

    *b = _block_copy(*b);
    *a = _block_copy(*a);

    c++;
}

int main(void)
{
    counter_t pre, post;

    linkedCounters(&post, &pre);

    printf("%d %d, %d, %d\n",
        pre(), post(), pre(), post());

    return 0;
}
```

From: blockCapture.m

Both of these counters refer to the same variable in memory: one returns it then increments it; the other increments it then returns it. When