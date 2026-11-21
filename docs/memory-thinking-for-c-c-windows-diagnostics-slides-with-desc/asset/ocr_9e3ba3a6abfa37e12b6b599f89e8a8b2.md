# In-place Allocation

+   - Placement new
+   - #include <new>
+   - operator new (size_t, void*, ...)
+   - delete must not be called

```
char buf[sizeof(int)];
int *pi = new(buf) int;
*pi = 1;
...
char *pbuf = new char[sizeof(int)];
pi = new(pbuf) int;
*pi = 2;
delete[] pbuf;
```

If we want to reuse existing memory buffers, we can use placement new.

The code examples corresponding to the memory diagrams:

```
char buf[sizeof(int)];
int *pi = new(buf) int;
*pi = 1;

char *pbuf = new char[sizeof(int)];
pi = new(pbuf) int;
*pi = 2;
delete[] pbuf;
```