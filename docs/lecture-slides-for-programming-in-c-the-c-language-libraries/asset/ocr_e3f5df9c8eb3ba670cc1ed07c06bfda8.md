+   - consider array/vector container with int elements:

![](bbox=[0.153, 0.206, 0.582, 0.368])

+   - suppose we want to set all elements in container to zero

+   - we could use code like:

```
// int* begin; int* end;
for (int* iter = begin; iter != end; ++iter)
    *iter = 0;
```

+   - could we make similar-looking code work for more complicated organization like doubly-linked list?

+   - yes, create user-defined type that provides all pointer operations used above (e.g., dereference, increment, comparison, assignment)

+   - this leads to notion of iterator